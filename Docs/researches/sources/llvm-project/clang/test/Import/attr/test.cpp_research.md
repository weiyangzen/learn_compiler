# Research: sources/llvm-project/clang/test/Import/attr/test.cpp

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Import/attr/test.cpp`
Purpose: checks imported attributes survive and attach to the right AST nodes. Important checks: `ConstAttr` on `f`, `PackedAttr` beneath `IndirectFieldDecl` field chain, and `LoopHintAttr` inside `AttributedStmt`. Integration role: importer correctness for attribute deserialization and source locations. Risk/study note: this is sensitive to AST node ordering in dumps.
