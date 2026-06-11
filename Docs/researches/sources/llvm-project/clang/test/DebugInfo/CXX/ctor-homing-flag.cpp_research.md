# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-flag.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-flag.cpp`
Purpose: tests when `-fuse-ctor-homing` takes effect relative to debug-info kind. Key symbol is `struct A { A(); } TestA;` and the differing expectations for forward-declared vs full type metadata under `constructor`, `limited`, `standalone`, or no debug. Integration role: constructor-homing policy gating.
