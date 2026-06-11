# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-vaargs.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-vaargs.c`
Purpose: general AIX varargs ABI test with struct extraction and `va_copy`; key symbols are `struct x { double b; long a; }`, `testva`, `__builtin_va_arg` for the struct and then `int`, and bitness-specific pointer increments plus `llvm.memcpy` width; integration role is preserving varargs layout semantics across AIX32/AIX64; risk/study note: it highlights that struct varargs are copied out of the argument area rather than loaded field-by-field.
