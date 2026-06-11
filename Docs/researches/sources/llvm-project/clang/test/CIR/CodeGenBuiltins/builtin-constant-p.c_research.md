# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-constant-p.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-constant-p.c`
- Purpose: semantic regression suite for `__builtin_constant_p` across expressions, globals, arrays, function pointers, compound literals, and unevaluated side-effecting expressions.
- Important symbols: `cir.is_constant` / `llvm.is.constant.*` appear only when the result is not trivially folded; many cases are expected to fold to literal `0` or `1`, while `test0` and `test6` preserve dynamic evaluation into `llvm.is.constant`.
- Dependencies/integration/risk/study notes: depends on front-end constant-ness classification more than backend lowering; high-value risk areas are accidental evaluation of side-effecting operands (`test11`) and over/under-folding when lvalues, aggregates, or function addresses are involved.
