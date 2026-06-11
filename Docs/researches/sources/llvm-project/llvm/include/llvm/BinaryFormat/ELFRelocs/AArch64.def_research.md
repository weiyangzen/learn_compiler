# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AArch64.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AArch64.def`
Purpose: X-macro list of AArch64 ELF relocation codes for both ELF64 and AArch64 ILP32/ELF32 variants.

Important symbols/configuration: static relocations, TLS families (`TLSGD`, `TLSLD`, `TLSLE`, `TLSDESC`), dynamic relocations (`COPY`, `GLOB_DAT`, `JUMP_SLOT`, `RELATIVE`, `IRELATIVE`), and Pointer Authentication relocations (`R_AARCH64_AUTH_*`).

Dependencies: requires `ELF_RELOC` to be defined by the includer; comments reference the Arm ABI docs.

Integration role: included by `ELF.h` to materialize enum constants used by relocation parsing, printing, assembly, and linking.

Risks: sparse numbering, mixed 64-bit and P32 namespaces in one file, and ABI-evolution areas like PAuth relocations make maintenance sensitive to spec updates.

Study notes: the file is organized by relocation family, which mirrors how linkers reason about them. The PAuth block is a clear newer extension compared with the older static/dynamic/TLS sets.
