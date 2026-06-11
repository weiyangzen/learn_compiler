# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PreISelIntrinsicLowering.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PreISelIntrinsicLowering.h`
- Purpose: declares module pass lowering certain IR intrinsics before instruction selection.
- Important symbols: `PreISelIntrinsicLoweringPass`, stored `TargetMachine*`, `run(Module&, ModuleAnalysisManager&)`.
- Dependencies: IR pass manager, `Module`, `TargetMachine`.
- Integration role: pre-isel IR cleanup for `llvm.load.relative` and `llvm.objc.*` intrinsics.
- Risks: must run late enough that other IR passes do not fold/reshape the unsafe forms mentioned in the comment.
- Study notes: header explicitly documents the intrinsic families it handles.
