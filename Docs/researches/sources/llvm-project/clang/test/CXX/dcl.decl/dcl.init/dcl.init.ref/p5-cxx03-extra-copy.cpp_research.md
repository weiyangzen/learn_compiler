# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx03-extra-copy.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx03-extra-copy.cpp`
Purpose: confirms C++03 still checks availability of a copy constructor when binding a reference to a temporary, even if no copy is emitted. `X2`, `X3`, `X4`, and `X5` show inaccessible copies, bad default arguments, and recursive default arguments; warnings are used because this is an extension path. Integration is version-specific compatibility and SFINAE behavior when those copy checks fail.
