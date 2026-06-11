# Research: sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-4.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-4.c`
Purpose: Armv6 exclusive builtin test for architectures with only 4-byte exclusives. It accepts `int *` for `ldrex/strex`, rejects other widths, and rejects all `ldrexd/strexd`. Integration role: complements the previous ARM file with an older architecture capability matrix.
