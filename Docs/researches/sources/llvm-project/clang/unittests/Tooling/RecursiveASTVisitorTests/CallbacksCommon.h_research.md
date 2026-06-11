# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksCommon.h

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksCommon.h`
Purpose: shared harness for callback-order tests. Key symbols: `ShouldTraversePostOrder`, template `RecordingVisitorBase`, `stmtToString`, `recordCallback`, and `visitorCallbackLogEqual`. Deps: `CRTPTestVisitor.h`, gtest. Role: normalizes statement rendering and indentation so per-node callback tests stay readable. Risks/study notes: `stmtToString` only special-cases a few node kinds; adding new callback suites may need more pretty-print support.
