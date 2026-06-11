# Research: sources/llvm-project/clang/test/Driver/riscv-be.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-be.c`
- Purpose: tests experimental big-endian RISC-V target handling.
- Important configuration: warning suppression via `-Wno-riscv-be-experimental`, big-endian Linux dynamic-linker names, and GCC multilib path/layout expectations for BE toolchains.
- Dependencies: registered RISC-V target, multilib input trees, `FileCheck`.
- Integration role: documents how BE triples alter linker emulation, runtime paths, and multilib directory selection.
- Risks: strongly tied to GCC-style SDK layout and exact dynamic-linker names.
- Study note: this is a focused variant of the broader RISC-V toolchain tests, specialized for BE support.
