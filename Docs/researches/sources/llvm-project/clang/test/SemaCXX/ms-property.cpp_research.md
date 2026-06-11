# Research: sources/llvm-project/clang/test/SemaCXX/ms-property.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-property.cpp`
- `Purpose / integration`: Main positive test for Microsoft properties, including scalar and multidimensional indexed properties, templates, AST printing, PCH round-trip, and C++23 explicit-object member getters.
- `Key points`: `S` and `St<T>` drive read/write/increment/assignment behavior; `Test1::X` checks simple getter-only property; `X` and `Y` exercise property getters bound to implicit-object, static, and explicit-object member functions. This is the reference test for property lowering semantics.
