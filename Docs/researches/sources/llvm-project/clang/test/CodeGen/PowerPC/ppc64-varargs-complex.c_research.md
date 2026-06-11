# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-varargs-complex.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-varargs-complex.c`
Purpose: Tests big-endian/AIX-style ppc64 vararg extraction of small `_Complex` types.

Important symbols/configuration: `testva` uses `va_arg` for `_Complex int`, `_Complex short`, `_Complex char`, `_Complex float`; checks inspect byte offsets inside 16-byte vararg slots.

Dependencies: `<stdarg.h>`, varargs lowering.

Integration role: Locks down endianness-sensitive slot layout for complex varargs.

Risks: Offsets like `+4/+12`, `+6/+14`, `+7/+15` are subtle ABI details and easy to break if va_list modeling changes.

Study notes: Each complex value occupies a 16-byte slot, but the real/imag parts are loaded from right-justified subfields under this ABI.
