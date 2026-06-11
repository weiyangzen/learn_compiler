# Research: sources/llvm-project/clang/test/DebugInfo/CXX/nodebug.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/nodebug.cpp`
Tests `nodebug` suppression for globals, types, static members, locals, and typedefs using a macro-controlled `NODEBUG` attribute. Integration is broad because it checks not just variable omission but cascading type omission (`S1`, typedefs), so the risk is partial suppression that leaves dangling or unexpectedly retained metadata.
