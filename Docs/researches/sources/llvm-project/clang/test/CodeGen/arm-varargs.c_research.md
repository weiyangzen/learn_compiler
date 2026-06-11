# Research: sources/llvm-project/clang/test/CodeGen/arm-varargs.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-varargs.c`
Purpose: comprehensive `va_arg` ABI test for ARM EABI, covering ints, doubles, HFAs, ordinary/overaligned/underaligned fundamental types, structs whose alignment changes via type or member attributes, and `va_start`. The checks validate how Clang advances the va-list cursor, when it aligns with `llvm.ptrmask`, and when it copies into an `sret` destination versus returning/load-coercing directly.

Dependencies/integration: includes `<stdarg.h>` and runs for little- and big-endian ARM EABI triples. Study note: this file is effectively a reference for ARM vararg layout policy; the subtle distinction between struct attribute alignment affecting size versus member alignment affecting passing rules is the most important reading point.
