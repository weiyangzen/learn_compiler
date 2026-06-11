# Research: sources/llvm-project/clang/test/CodeGenCXX/c99-variable-length-array.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/c99-variable-length-array.cpp`
- Purpose: tests C++ CodeGen for VLAs with object lifetimes and a past crash in templated multidimensional VLAs.
- Key pieces: `f(int argc, const char* argv[])` with `X`, VLA `argv2`, and `Y`; namespace `PR11744` template `f<T>(int)`.
- Integration / risks / study notes: verifies `llvm.stacksave/stackrestore` cleanup order relative to destructors and ensures no use-after-free-style crash in the template case; cleanup sequencing is the critical risk.
