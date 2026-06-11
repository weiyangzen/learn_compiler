# Research: sources/llvm-project/clang/test/CodeGenCXX/PR5050-constructor-conversion.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/PR5050-constructor-conversion.cpp`
Checks copy-initialization from derived `B` to base `A` uses `A(const A&, int = 1)` with the default argument. Integration role is derived-to-base conversion selecting the copy constructor rather than trivial bitcopy.
