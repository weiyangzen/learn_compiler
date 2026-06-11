# Research: sources/llvm-project/clang/test/Parser/traditional_arg_scope.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/traditional_arg_scope.c`
- Purpose: K&R argument-scope regression.
- Key details: `x(a)` returns `a`, while `y(b)` returning `a` correctly errors because `a` is not in scope; `a(a)` is a PR2332 regression ensuring self-named K&R parameters work.
- Integration/risk/study notes: legacy function-definition scope rules.
