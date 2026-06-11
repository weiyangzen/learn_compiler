# Research: sources/llvm-project/clang/test/PCH/stmt-attrs.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/stmt-attrs.cpp`
Purpose: AST-print regression for statement attributes on a `NullStmt` serialized through PCH. `test(int)` uses two `[[clang::fallthrough]]` attributes on a single null statement in a `switch`; the consumer calls `test(1)`, and `FileCheck` expects both attributes preserved. Risk is attribute coalescing or loss on non-declaration statements.
