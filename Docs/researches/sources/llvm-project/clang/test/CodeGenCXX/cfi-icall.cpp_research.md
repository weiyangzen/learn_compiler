# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-icall.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-icall.cpp`
- Purpose: tests CFI-icall metadata generation for functions whose parameter types have internal linkage.
- Key pieces: anonymous-namespace `S`, internal `f(S)`, `g()` assigning it to a function pointer, and distinct unnamed metadata nodes.
- Integration / risks / study notes: confirms Clang does not require externally stable mangled names for hidden types and instead uses unnamed metadata nodes; this is mainly about metadata identity.
