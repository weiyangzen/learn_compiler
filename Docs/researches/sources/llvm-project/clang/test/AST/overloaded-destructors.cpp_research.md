# Research: sources/llvm-project/clang/test/AST/overloaded-destructors.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/overloaded-destructors.cpp`
JSON AST regression for destructor overload resolution constrained by `requires` clauses. `template struct A<N>` instantiations are checked for `definitionData` flags such as `trivial`, `nonTrivial`, `isLiteral`, `isTriviallyCopyable`, and `canPassInRegisters`, with separate expectations for Linux/Win32; risk is subtle propagation from selected destructor to class properties after constrained overload resolution.
