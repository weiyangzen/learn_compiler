# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/available_externally-vtable.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/available_externally-vtable.cpp`
Relative-vtable ABI regression ensuring `available_externally` vtables do not gain aliases, since they are never emitted from this TU. Integration role is linkage-aware alias suppression for optimization-only vtable definitions.
