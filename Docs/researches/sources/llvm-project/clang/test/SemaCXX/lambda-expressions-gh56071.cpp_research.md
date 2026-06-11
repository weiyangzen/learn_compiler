# Research: sources/llvm-project/clang/test/SemaCXX/lambda-expressions-gh56071.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-expressions-gh56071.cpp`
Purpose: regression for dependent return-type deduction and nested generic lambdas inside fold-like helper patterns. Symbols/config: `lambda_wrapper`, `bw`, `check_return_type`, and namespaces `test1`/`test2` with outer and inner generic lambdas. Dependencies/integration: acceptance/no-crash test for template instantiation through nested lambdas. Risks/study: the interesting part is that inner lambda return types depend on captured outer generic parameters.
