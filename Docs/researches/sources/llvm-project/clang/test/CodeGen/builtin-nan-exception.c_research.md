# Research: sources/llvm-project/clang/test/CodeGen/builtin-nan-exception.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-nan-exception.c`
Target-agnostic NaN constant-generation test run across AArch64, Lanai, RISC-V, and x86_64. It asserts that signaling/quiet NaN spellings from `__builtin_nan*`/`__builtin_nans*` become the expected IR constants, and that truncating double NaNs to float may quiet them without turning default FP exception behavior into a compile-time failure.
