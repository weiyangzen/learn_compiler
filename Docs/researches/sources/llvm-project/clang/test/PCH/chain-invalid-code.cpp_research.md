# Research: sources/llvm-project/clang/test/PCH/chain-invalid-code.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-invalid-code.cpp`
Purpose: robustness test ensuring chained PCH with invalid code does not crash during later use. Important symbols are bad include `"non-existent-header.h"`, incomplete `ForwardCls` embedded by value in `B`, and `test()` with unused variable warning. Dependencies/integration: error recovery, chained AST emission with `-verify`, and later import. Risk/study note: correctness is secondary; stability under broken inputs is the goal.
