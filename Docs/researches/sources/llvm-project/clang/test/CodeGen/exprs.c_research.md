# Research: sources/llvm-project/clang/test/CodeGen/exprs.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exprs.c`
Purpose: broad expression codegen regression suite covering `sizeof`/`alignof` on functions/void, pointer arithmetic, varargs promotion, statement expressions, no-op lvalue casts, vector-ish member access, `__func__`, incomplete types, and many historic crash cases. Symbols `test` through `f20` plus globals `x/y/t1/t2` make this a semantic stress file; risk is accidental folding, incorrect lvalue/rvalue treatment, or missed side effects.
