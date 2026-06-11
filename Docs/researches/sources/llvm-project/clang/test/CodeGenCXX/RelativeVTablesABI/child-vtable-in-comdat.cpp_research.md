# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-vtable-in-comdat.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-vtable-in-comdat.cpp`
Variant where only child `B`’s vtable is emitted in COMDAT because creating a `B` instance requires it, while `A`’s is referenced externally without alias creation. Integration role is selective vtable materialization in relative-vtable mode.
