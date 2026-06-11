# Research: sources/llvm-project/clang/test/DebugInfo/CXX/lambda.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda.cpp`
Purpose: line-tables-only regression for lambda capture initialization vs lambda declaration/call source locations. Key symbol is `lambda_in_func(int &ref)` with a reference-capturing local lambda. Study note: this is about precise line/column attribution, not rich type DI.
