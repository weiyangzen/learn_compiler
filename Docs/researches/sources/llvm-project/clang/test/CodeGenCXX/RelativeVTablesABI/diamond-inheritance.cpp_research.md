# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-inheritance.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-inheritance.cpp`
Relative-vtable ABI regression for non-virtual diamond-shaped multiple inheritance. `A`, `B`, `C`, `D` and `D_foo` validate multi-table layout, non-primary thunk entries, and alias creation; study notes should focus on the secondary table for the `C` base with negative offset-to-top.
