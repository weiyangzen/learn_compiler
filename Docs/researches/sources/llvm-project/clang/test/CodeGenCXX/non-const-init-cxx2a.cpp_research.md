# Research: sources/llvm-project/clang/test/CodeGenCXX/non-const-init-cxx2a.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/non-const-init-cxx2a.cpp`
Purpose: verifies a global object with constexpr ctor but non-trivial constexpr dtor still gets dynamic destruction registration because its stored state may change. Key symbols are `B` and global `b`. Dependencies/integration: C++20 initialization/destruction rules on Darwin. Risks/study notes: complements `no-const-init-cxx2a.cpp`: construction can be constant, destruction still needs runtime handling.
