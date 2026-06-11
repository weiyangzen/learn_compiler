# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-nvcall.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-nvcall.cpp`
- Purpose: MSVC CFI-nvcall test where a nonvirtual call is made through a type with a virtual base.
- Key pieces: `foo`, template `bar<T>`, `baz`, and `f(baz*) { z->g(); }`.
- Integration / risks / study notes: validates the same virtual-base address-adjustment machinery used before the type test on a nonvirtual member call; MS ABI details dominate the risk.
