# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-dtor/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-dtor/b.h`
Defines inline `X::~X(){}` for a repeated `struct X`, then includes `a.h`; role is destructor definition merge ordering regression.
