# Research: sources/llvm-project/clang/test/CodeGen/builtin-dump-struct.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-dump-struct.c`
Purpose: exhaustive IR check for `__builtin_dump_struct`. `struct A` spans scalars, pointers, arrays, nested struct/anonymous struct/union members, bitfields, and complex numbers; `test` ensures the builtin expands into a sequence of `printf` calls with the correct format strings, type names, field names, and field extraction logic. Integration role: locks down source-to-runtime pretty-print expansion rather than an LLVM intrinsic. Risk/study note: bitfield extraction and nested-struct recursion are the most informative subcases.
