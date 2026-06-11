# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterUsageInfo.cpp

Source group: `group-006301-3222184d5fe9`
Grouped report: `Docs/researches/groups/group-006301-3222184d5fe9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterUsageInfo.cpp`
Purpose: stores and prints per-function physical register clobber masks for LLVM’s interprocedural register allocation infrastructure.

Important symbols/configuration:
- `PhysicalRegisterUsageInfo` owns a `RegMasks` map from `Function*` to stored regmask vectors and an attached `TargetMachine`.
- Lifecycle: `setTargetMachine`, `doInitialization`, `doFinalization`, `storeUpdateRegUsageInfo`, `getRegUsageInfo`, `print`.
- Analysis/pass wrappers: `PhysicalRegisterUsageAnalysis`, `PhysicalRegisterUsageInfoPrinterPass`, and legacy `PhysicalRegisterUsageInfoWrapperLegacy`.
- External option `PrintRegUsage` controls final printing.

Dependencies:
- Depends on IR-level `Module`/`Function` and target-side `TargetMachine` / `TargetSubtargetInfo` / `TargetRegisterInfo`.
- Uses `MachineOperand::clobbersPhysReg` to interpret stored regmask bits when printing.

Integration role:
- This is metadata storage, not transformation logic.
- Lets later passes or tooling query which physical registers a function clobbers, enabling interprocedural RA decisions and diagnostics.

Risks:
- `print` assumes `TM` has been set and that stored regmasks are target-compatible.
- Storage is purely by `Function*`; invalidation is module-analysis-based and intentionally simple/stateless.

Study notes:
- Small file; the interesting part is architectural: it bridges machine-level regmask summaries into a reusable module analysis.
- The printed output is function-name ordered and enumerates all clobbered physical registers via TRI names, which is useful when tracing IPA register-allocation behavior.
