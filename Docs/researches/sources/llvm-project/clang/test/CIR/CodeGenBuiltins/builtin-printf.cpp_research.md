# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-printf.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-printf.cpp`
- Purpose: checks that `__builtin_printf` becomes ordinary variadic `printf` calls and that format literals are emitted as globals.
- Important symbols: private globals `@.str` and `@.str.1`, `cir.get_global` + array-to-pointer decay, and three call shapes: null format, single `%s`, and `%s %d\n`.
- Dependencies/integration/risk/study notes: integration covers string-literal materialization and varargs call construction; risk is mostly in pointer decay and preserving `noundef`/variadic calling structure.
