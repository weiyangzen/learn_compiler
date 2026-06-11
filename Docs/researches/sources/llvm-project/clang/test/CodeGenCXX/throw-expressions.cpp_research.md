# Research: sources/llvm-project/clang/test/CodeGenCXX/throw-expressions.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expressions.cpp`
Covers throw in comma expressions, conditional expressions, lvalue-returning expressions, and a global reference initialized from a conditional with a throw arm. The `test5`/`test6` CFG checks are especially important because they verify branch structure and that throw arms end in `unreachable`. Good study file for expression-category preservation when one branch never returns.
