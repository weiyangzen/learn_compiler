# Research: sources/llvm-project/clang/test/CodeGenCXX/no-elide-constructors.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-elide-constructors.cpp`
Purpose: checks `-fno-elide-constructors` forces copy/move construction of return values, while normal builds can elide them, across several targets/address spaces. Key symbols are `X` and `Test()`. Dependencies/integration: copy elision rules, C++98 vs C++11 move behavior, and non-default alloca address spaces for AMDGPU/SPIR-V. Risks/study notes: destructor calls may still appear in elided runs due to dead guarded paths, as noted inline.
