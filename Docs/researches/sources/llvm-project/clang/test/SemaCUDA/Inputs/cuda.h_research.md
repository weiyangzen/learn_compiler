# Research: sources/llvm-project/clang/test/SemaCUDA/Inputs/cuda.h

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCUDA/Inputs/cuda.h`
Minimal fake CUDA/HIP runtime declarations used by Clang tests instead of real SDK headers. It defines attribute macros, `dim3`, stream/error types, launch configuration functions, and placement `new` overloads for host and device; integration role is providing just enough ABI surface for parsing and semantic analysis.
