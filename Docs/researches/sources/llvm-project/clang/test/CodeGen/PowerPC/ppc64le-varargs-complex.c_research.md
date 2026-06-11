# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-complex.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-complex.c`
Purpose: Little-endian companion to `ppc64-varargs-complex.c`, testing vararg extraction of small complex types.

Important symbols/configuration: Same `testva` cases, but offsets are `0/+8` inside each 16-byte slot rather than right-justified BE offsets.

Dependencies: `<stdarg.h>` and target varargs ABI.

Integration role: Captures endian-specific va_arg layout for complex numbers.

Risks: Easy to regress by sharing logic with BE path. Alignment is still 8, but load offsets differ materially.

Study notes: Comparing this file with the BE version is the clearest way to understand PPC64 vararg slot endianness effects.
