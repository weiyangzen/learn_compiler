# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-literal-suffix.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-literal-suffix.cpp`
Purpose: tests Itanium encodings for literal suffixes inside dependent constant expressions used in array extents. Key templates `g3`-`g6` cover `5.0`, `5.0L`, `5`, and `5L`; triples `mips-none-none` and `powerpc64-none-none` distinguish two `long double` encodings via `FP64` vs `FP128`. Integration role: validates that literal kind and target-specific `long double` format are preserved in mangled names. Risk: easy place for constant-folding or type-canonicalization bugs to erase suffix distinctions.
