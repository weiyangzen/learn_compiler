# Research: sources/llvm-project/llvm/lib/Analysis/KernelInfo.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/KernelInfo.cpp`
- Purpose: Collects kernel-oriented function properties and emits them as optimization remarks rather than returning a structured analysis object.
- Important symbols/configuration: Internal `KernelInfo` accumulator tracks linkage/kernel status, launch bounds, allocas, call categories, invoke count, target flat address space, and flat-address-space memory accesses. `emitKernelInfo()` drives collection and remark emission. `KernelInfoPrinter::run()` is gated on `isPassedOptRemarkEnabled("kernel-info")`.
- Dependencies: `OptimizationRemarkEmitter`, `TargetIRAnalysis`/`TargetTransformInfo`, debug info helpers (`findDVRDeclares`, `DbgVariableRecord`), `DataLayout`, IR instruction classes.
- Integration role: Diagnostic/pass-pipeline utility for GPU/kernel analysis, relying on TTI for target-specific notions like flat address space and launch bounds.
- Risks: Counts are remark-only and not preserved as reusable analysis state. `AllocaInst::getAllocationSize()` assumes fixed-size result when present. Flat-address-space accounting only covers explicitly handled instruction classes and mem intrinsics.
- Study notes: Remarks are intentionally rich: helper routines try to recover source/debug names, artificial-variable status, inline asm, and whether direct calls target defined functions in the same module.
