# Research: sources/llvm-project/clang/test/CodeGen/builtin_clrsb.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_clrsb.c`
Regression for `__builtin_clrsb` and `__builtin_clrsbll`. It shows Clang implements count-leading-redundant-sign-bits by sign-testing, conditionally inverting, then using `llvm.ctlz` minus one; risk is signed-width mishandling or missing truncation on the `long long` path.
