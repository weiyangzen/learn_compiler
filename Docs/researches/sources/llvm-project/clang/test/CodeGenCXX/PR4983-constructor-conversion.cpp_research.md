# Research: sources/llvm-project/clang/test/CodeGenCXX/PR4983-constructor-conversion.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/PR4983-constructor-conversion.cpp`
Basic constructor-conversion regression: struct `B` initializes member `A` from string literal in its ctor initializer, and `f()` constructs `A` directly. Integration role is overload resolution plus constructor call emission.
