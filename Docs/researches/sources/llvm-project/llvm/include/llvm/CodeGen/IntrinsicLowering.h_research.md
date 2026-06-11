# Research: sources/llvm-project/llvm/include/llvm/CodeGen/IntrinsicLowering.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/IntrinsicLowering.h`
- Purpose: defines a small legacy-style helper object for lowering intrinsic calls to non-intrinsic IR/library forms where possible.
- Important symbols: `IntrinsicLowering` storing `DataLayout` and a `Warned` flag, `LowerIntrinsicCall(CallInst *)`, and static `LowerToByteSwap(CallInst *)`.
- Dependencies: `CallInst`, `DataLayout`.
- Integration role: supports frontends or backends that need intrinsic expansion without teaching every consumer about frontend-specific intrinsics.
- Risks/invariants: comment explicitly distinguishes intrinsics that must remain codegen-handled versus those safe to lower; lowering inserts code after the original call and deletes the call, so callers must tolerate in-place IR mutation.
- Study notes: narrow API, but semantically important for older or special-purpose lowering paths.
