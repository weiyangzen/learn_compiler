# Research: sources/llvm-project/clang/test/CodeGen/builtin-complex.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-complex.c`
Purpose: checks `__builtin_complex` initialization and return lowering for multiple scalar element types. `global` verifies constant aggregate emission for `_Complex T`, and `test` checks the frontend stores real and imaginary parts into the returned pair structure. Integration role: confirms complex builtins operate uniformly across `float`, `double`, `long double`, and `__float128`. Risk/study note: target-specific IR element types differ, but the aggregate shape is always `{T, T}`.
