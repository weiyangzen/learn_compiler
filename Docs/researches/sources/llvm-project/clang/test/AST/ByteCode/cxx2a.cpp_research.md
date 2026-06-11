# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx2a.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx2a.cpp`
C++2a/C++20-era regression file covering constrained constructors (`S<N>` with `requires` and `consteval`), covariant virtual returns in constexpr, complex destructor-ordering during abnormal control flow, `typeid` semantics on polymorphic vs non-polymorphic operands, pure virtual calls during construction, pseudo-destruction and reconstruction, member-pointer downcast misuse (`GH150705`), and dependent `requires` expressions in a default template argument. It integrates as an early C++20 stress file for new language constructs, with main risk areas in virtual dispatch/typeid modeling and control-flow cleanup.
