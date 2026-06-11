# Research: sources/llvm-project/llvm/include/llvm/Analysis/OptimizationRemarkEmitter.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/OptimizationRemarkEmitter.h`
- Purpose: analysis/service object for emitting optimization remarks with optional hotness.
- Important symbols: `OptimizationRemarkEmitter`, constructors including on-demand `OptimizationRemarkEmitter(const Function *)`, `emit`, `enabled`, `allowExtraAnalysis`, `OptimizationRemarkEmitterWrapperPass`, `OptimizationRemarkEmitterAnalysis`, `ore::NV`, `ore::setIsVerbose`, `ore::setExtraArgs`.
- Dependencies: uses `BlockFrequencyInfo`, diagnostics infrastructure, pass managers, and `LLVMRemarkStreamer`/diag handler access through `LLVMContext`.
- Integration role: standard channel for passes to report performed/missed optimizations while optionally piggybacking on BFI for hotness filtering.
- Risks/study notes: the on-demand constructor may be expensive when hotness is requested because it computes BFI; passes should prefer the analysis result when available. The templated `emit` avoids building remarks unless some remark sink is enabled.
