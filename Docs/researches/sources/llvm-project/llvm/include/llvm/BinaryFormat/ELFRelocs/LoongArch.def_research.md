# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/LoongArch.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/LoongArch.def`
Purpose: LoongArch relocation registry aligned to psABI revisions, including newer spec additions.

Important symbols/configuration: core dynamic/TLS relocations, stack-machine `SOP_*` relocations, non-stack-machine direct relocations, relaxation/alignment, TLS descriptor support, and recently added `CALL30`/`PCADD_*` families. Comments pin several additions to specific ABI PRs/commits.

Dependencies: only `ELF_RELOC`; comments explicitly cite upstream spec sources and revisions.

Integration role: central relocation enum list for LoongArch ELF consumers.

Risks: this file tracks a moving spec, including additions from future ABI versions noted in comments; version skew with binutils/specs is the main maintenance hazard.

Study notes: it is one of the most documentation-rich `.def` files. The split between stack-machine and direct relocations is the key conceptual distinction.
