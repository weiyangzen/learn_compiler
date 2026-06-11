# Research: sources/llvm-project/clang/test/CodeGen/2004-02-13-BuiltinFrameReturnAddress.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-02-13-BuiltinFrameReturnAddress.c`
Purpose: checks builtins lower to LLVM intrinsics. Key functions are `__builtin_return_address(1)` and `__builtin_frame_address(0)` with checks for `llvm.returnaddress`/`llvm.frameaddress`.
