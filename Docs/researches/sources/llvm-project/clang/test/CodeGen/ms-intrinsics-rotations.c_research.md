# Research: sources/llvm-project/clang/test/CodeGen/ms-intrinsics-rotations.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-intrinsics-rotations.c`
Purpose: tests rotate intrinsics `_rotl/_rotr` and width-specific variants. All cases must lower to `llvm.fshl` or `llvm.fshr`, with `unsigned long` changing width depending on target ABI. Integration role is rotate builtin normalization; risk is type-width mismatches on LP64 vs 32-bit-long targets.
