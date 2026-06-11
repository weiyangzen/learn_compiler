# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-three-params-variable.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-three-params-variable.cpp`
Purpose: tests builtin `__builtin_assume_aligned(x, 0x100000000, offset)` where the offset is runtime-variable. Important symbols/configuration: `caller(char **x, unsigned long offset)`. Dependencies/integration: emits dynamic offset subtraction before masking, then `llvm.assume` with both alignment and offset operands. Risks/study notes: this is the direct builtin analogue of the function-attribute offset test, useful for comparing source routes to the same IR contract.
