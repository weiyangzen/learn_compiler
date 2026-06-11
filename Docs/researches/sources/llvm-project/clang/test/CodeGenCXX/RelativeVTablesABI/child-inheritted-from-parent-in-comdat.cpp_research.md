# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-inheritted-from-parent-in-comdat.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-inheritted-from-parent-in-comdat.cpp`
Cross-COMDAT relative-vtable test where both parent and child vtables/RTTI participate, with `A` inline and `B` key-function-defined here. Integration role is COMDAT ownership plus alias emission under relative vtables; the main study note is how parent/child emission differs based on key function and use.
