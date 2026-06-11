# Research: sources/llvm-project/clang/test/Driver/avr-ld.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/avr-ld.c`
- Purpose: exhaustive AVR linker-driver matrix for `-mmcu`, `-mrelax`, `-fuse-ld`, LTO, and relocatable `-r` behavior.
- Key coverage: checks MCU-to-linker-mode mapping (`-mavr2`, `-mavr25`, `-mavr5`, `-mavrtiny`, `-mavrxmega*`), per-MCU `--defsym=__DATA_REGION_ORIGIN__=...`, `-l<mmcu>` library selection, and `lld` script selection via `-T`.
- Dependencies/integration: uses `%clang -###`, `FileCheck`, and `%S/Inputs/basic_avr_tree`; it is effectively the external contract for AVR linker argument synthesis.
- Risks/study notes: very order-sensitive; the `-r` cases intentionally suppress default libs and GC flags. One visible risk is the `LINLC-NOT` typo, which appears to leave one intended negative `--relax` check inactive.
