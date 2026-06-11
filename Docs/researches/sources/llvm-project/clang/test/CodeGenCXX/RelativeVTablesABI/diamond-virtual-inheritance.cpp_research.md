# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-virtual-inheritance.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-virtual-inheritance.cpp`
Most complex relative-vtable test here: virtual diamond inheritance with construction vtables, VTTs, virtual-base offsets, and dynamic dispatch through a virtually inherited base. Integration role is full virtual-inheritance ABI layout under relative vtables, with high risk/brittleness because every offset and VTT slot is explicitly checked.
