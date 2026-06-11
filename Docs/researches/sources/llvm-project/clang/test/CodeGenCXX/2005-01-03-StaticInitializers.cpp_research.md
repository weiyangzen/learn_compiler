# Research: sources/llvm-project/clang/test/CodeGenCXX/2005-01-03-StaticInitializers.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2005-01-03-StaticInitializers.cpp`
Constant-expression regression checking pointer arithmetic on a null-based member-array address yields the expected integer initializer. `XX` should become constant `4`, so this exercises offsetof-like folding.
