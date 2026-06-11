# Research: sources/llvm-project/clang/test/Parser/lambda-misplaced-capture-default.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/lambda-misplaced-capture-default.cpp`
- Purpose: diagnostics for lambda capture defaults placed incorrectly or redundantly.
- Key details: covers bare `&`/`=` misplaced after captures, invalid init-captures, duplicate `&` under `&` default, `this` capture misuse, pack captures, and a GH regression involving braced-init construction.
- Integration/risk/study notes: strong grammar test for lambda capture lists, especially pack and init-capture combinations.
