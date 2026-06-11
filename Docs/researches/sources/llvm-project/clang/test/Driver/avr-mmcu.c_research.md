# Research: sources/llvm-project/clang/test/Driver/avr-mmcu.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/avr-mmcu.c`
- Purpose: verifies `-mmcu` propagation into compile and assemble phases.
- Key coverage: `-target-cpu <mcu>` must appear in both `-cc1` and `-cc1as`; invalid `-mmcu=attiny11` is rejected for C/C++ input.
- Dependencies/integration: `%clang -### -save-temps`, many AVR MCU spellings, `FileCheck` prefixes `CHECK0..CHECKi`.
- Risks/study notes: this is compile/asm-only coverage; linker-side MCU consequences are covered elsewhere.
