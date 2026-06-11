# Research: sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/nested-scope.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/nested-scope.cpp`
Purpose: ensures `dbg.assign` carries a `!dbg` scope matching the lexical block of the variable it describes. Key symbols are `local`, the lexical block, and `CHECK-DAG` binding between `!DILocalVariable` scope and `!DILocation` scope. Integration is debug-scope propagation, not assignment semantics.
