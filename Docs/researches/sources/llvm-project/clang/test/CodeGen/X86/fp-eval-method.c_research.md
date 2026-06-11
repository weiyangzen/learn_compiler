# Research: sources/llvm-project/clang/test/CodeGen/X86/fp-eval-method.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fp-eval-method.c`
A small target-specific regression test: `f` confirms a simple `float` expression still lowers as float arithmetic, while `getEvalMethod` checks the compile-time value of `__FLT_EVAL_METHOD__` on i386 NetBSD/Linux configurations. The visible configuration is purely the target triple, not feature flags.

Its role is to pin frontend macro semantics separately from ordinary IR arithmetic lowering. Risk is minimal breadth: one arithmetic function and one macro query cannot expose broader evaluation-method bugs beyond this basic target contract.
