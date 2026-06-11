# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Lanai.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Lanai.def`
Purpose: Lanai relocation list.

Important symbols/configuration: small set of absolute, branch, 21-bit, and `HI16`/`LO16` relocations.

Dependencies: only `ELF_RELOC`.

Integration role: enum source for Lanai ELF support.

Risks: the target surface is small, so omissions are easy to notice but also easy to leave outdated if the backend changes.

Study notes: a minimal example of the shared X-macro relocation pattern.
