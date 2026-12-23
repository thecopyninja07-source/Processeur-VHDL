# Modélisation et implémentation d'un processeur (CPU) en VHDL

Rapport de projet sur la conception d'un processeur simple : de l'histoire du calcul à la
description VHDL des blocs de base (multiplexeurs, additionneurs, ALU, soustracteur).

> **English summary**: Academic report (in French) written during my engineering studies at
> École Polytechnique Internationale. It explains how a CPU works (fetch / decode / execute,
> RISC vs CISC, hardwired vs microprogrammed control unit, pipelining, Von Neumann vs Harvard)
> and then describes, bottom-up, the VHDL implementation of an 8-bit data path: 8-bit MUX,
> chained MUX, half adder, full adder, ripple-carry adder inside the ALU, and a two's
> complement subtractor.

---

## Informations sur le rapport

| Élément | Détail |
|---|---|
| Titre | Modélisation et implémentation d'un processeur (CPU) en VHDL sur carte FPGA |
| Auteur | Bahri Mohamed Chadhi |
| Encadrement | Mme Asma Ben Ammar |
| Établissement | École Polytechnique Internationale |
| Langue | Français |
| Format | Microsoft Word (`.docx`), 61 pages, 8 000 mots environ |
| Remarque | La description est faite en VHDL puis ciblée pour une carte FPGA |

Le rapport est disponible ici :

```
report/Modelisation_et_Implementation_Processeur_VHDL.docx
```

---

## Contenu du rapport

Le rapport suit une progression du général vers le particulier.

### 1. Introduction au projet
- Qu'est-ce qu'un processeur ? Définitions et rôle du CPU.
- Lecture d'un nom de processeur Intel (Pentium, Core i3 / i5 / i7 / i9, Xeon, Celeron).
- Tableau des générations Intel (2000–2022) et des mémoires DDR associées.

### 2. Voyage dans le temps : avant le microprocesseur
- Les premiers ordinateurs (ENIAC, MANIAC, Colossus, Harvard Mark I) et leurs usages.
- Les tubes à vide : cathode, anode, grille de commande, état binaire 0 / 1.
- Le câblage manuel et les relais électromagnétiques (Zuse Z3, Harvard Mark I).
- L'invention du transistor (1947, Bell Labs) et ses avantages.
- Les circuits intégrés (Jack Kilby 1958, Robert Noyce) et l'IBM System/360.
- Le premier microprocesseur : Intel 4004 (1971) et la loi de Moore.

### 3. Le processeur moderne
- Composants : unité de contrôle, ALU, registres, mémoire cache (L1, L2, L3), horloge, bus.
- Cycle d'instruction :
  - **Fetch** : PC, MAR, bus d'adresse, signal de lecture, MDR, CIR.
  - **Decode** : opcode et opérande, interprétation de l'instruction.
  - **Execute** : calcul, accès mémoire (LOAD / STORE), saut ou branchement.
- Architectures RISC et CISC : définition, caractéristiques, avantages, inconvénients et
  tableau comparatif complet. Exemple d'addition de deux nombres 8 bits en CISC et en RISC.
- Unité de contrôle câblée (hardwired) et microprogrammée : mots de contrôle,
  micro-instructions, contrôle horizontal et vertical, tableau comparatif.
- Pipeline : les 5 étages (Fetch, Decode, Execute, Memory, Write-back), analogie de la chaîne
  de montage, hazards (structurels, de données, de contrôle), solutions (stall, forwarding,
  prédiction de branchement), exemple chiffré 25 cycles contre 9 cycles.
- Architectures mémoire Von Neumann et Harvard : principes, avantages, inconvénients, tableau
  comparatif.

### 4. Briques fondamentales de la logique numérique
- Circuits combinatoires : demi-additionneur, additionneur complet, additionneur en cascade,
  multiplexeur, décodeur.
- Circuits séquentiels : bascule D, registres, compteur (PC), machine à états finis.

### 5. Conception bottom-up du processeur
Chaque bloc est expliqué (schéma, table de vérité) puis décrit en VHDL.

| Bloc | Rôle | Entités VHDL |
|---|---|---|
| Multiplexeur 8 bits | Choisit entre deux bus 8 bits avec `SEL` | `mux` |
| Multiplexeur à 4 entrées | Relie deux MUX à un MUX de sortie | `mux3` |
| Demi-additionneur | Additionne 2 bits : `Sum` avec XOR, `Cout` avec AND | — |
| Additionneur complet | Chaîne de demi-additionneurs avec retenue `Cin` | `full_adder` |
| ALU | Addition et soustraction avec un seul ripple-carry adder | — |
| Inversion | `bitwise_inv` : inverse un opérande si `EN = 1` | — |
| Réplication | `replicate` : copie un bit de contrôle sur 8 bits (masque) | — |
| Soustraction | `A - B = A + (~B) + 1` (complément à deux) | `subtractor` |

Extrait du code VHDL du multiplexeur 8 bits :

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity mux is
port (
    A, B : in  std_logic_vector(7 downto 0);
    SEL  : in  std_logic;
    Z    : out std_logic_vector(7 downto 0)
);
end mux;

architecture arch of mux is
begin
    Z <= A when SEL = '0' else B;
end arch;
```

Extrait du code VHDL de l'additionneur complet :

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity full_adder is
port (A, B, Cin : in  std_logic;
      Sum, Cout : out std_logic);
end full_adder;

architecture behavioral of full_adder is
begin
    Sum  <= A xor B xor Cin;
    Cout <= (A and B) or (Cin and (A xor B));
end behavioral;
```

---

## Comment lire le rapport

Le rapport est un fichier Word (`.docx`). Il s'ouvre avec :

- **Microsoft Word** (Windows, macOS)
- **WPS Office**
- **LibreOffice Writer** (gratuit, Windows, macOS, Linux)
- **Google Docs** : importer le fichier dans Google Drive, puis l'ouvrir.
- **Word Online** : ouvrir le fichier sur OneDrive.

Pour Linux uniquement :

```bash
sudo apt install libreoffice-writer
libreoffice report/Modelisation_et_Implementation_Processeur_VHDL.docx
```

---

## État du projet et limites

- Ce dépôt contient le **rapport** du projet (documentation et extraits de code VHDL).
- Le projet ne contient pas de projet FPGA complet (fichiers de contraintes, banc de test,
  bitstream). Les entités VHDL présentées (`mux`, `mux3`, `full_adder`, `subtractor`) sont
  dans le rapport.
- La chaîne complète de compilation VHDL (Quartus, Vivado, GHDL) n'est pas incluse.
- Le rapport est en français et garde le style de rédaction de l'époque du projet.

---

## Auteur

**Bahri Mohamed Chadhi**
GitHub : [@thecopyninja07-source](https://github.com/thecopyninja07-source)
LinkedIn : [Bahri Mohamed Chadhi](https://www.linkedin.com/in/bahri-mohamed-chadhi/)
Email : chadibahri44@gmail.com
