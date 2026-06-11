# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerVectorIntrinsics.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerVectorIntrinsics.h`
Purpose: exposes a utility to lower unary vector intrinsics with scalable vector operands into loops. Important API: `lowerUnaryVectorIntrinsicAsLoop(Module&, CallInst*)`, which deletes/replaces the original call on success. Dependencies are just `Module` and `CallInst` in the interface. Risk/study note: the helper is narrow by design, only covering unary intrinsics with vector args.
