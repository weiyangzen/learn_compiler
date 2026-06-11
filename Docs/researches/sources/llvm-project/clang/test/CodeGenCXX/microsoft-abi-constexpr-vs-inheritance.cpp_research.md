# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-constexpr-vs-inheritance.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-constexpr-vs-inheritance.cpp`
Shows that constexpr constructors still produce correctly initialized global objects with vftable pointers when the types are polymorphic and multiply inherited. `A a(42)` and `C c` are checked as concrete global initializers; the study point is that constant initialization must preserve Microsoft object layout, including multiple vfptrs.
