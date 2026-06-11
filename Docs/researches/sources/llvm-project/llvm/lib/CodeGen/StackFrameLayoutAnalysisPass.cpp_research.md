# Research: sources/llvm-project/llvm/lib/CodeGen/StackFrameLayoutAnalysisPass.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackFrameLayoutAnalysisPass.cpp`
Purpose: machine-function analysis pass that emits stack frame layout as optimization remarks, with CLI-friendly text plus structured YAML-style fields.

Important symbols/configuration:
- `StackFrameLayoutAnalysis::SlotType` classifies frame objects as `Spill`, `Fixed`, `VariableSized`, `StackProtector`, `Variable`.
- `SlotData` captures frame index, size, alignment, `StackOffset`, scalable flag, and sorting order.
- `run()` is gated by `isFunctionInPrintList()` and `Ctx.getDiagHandlerPtr()->isAnalysisRemarkEnabled(DEBUG_TYPE)`.
- `emitStackSlotRemark()` formats both fixed and scalable offsets; `emitSourceLocRemark()` attaches `DILocalVariable` location strings.
- Both legacy and new PM entrypoints are provided.

Dependencies:
- Machine IR/frame APIs: `MachineFunction`, `MachineFrameInfo`, `TargetFrameLowering`.
- Remarks infrastructure: `MachineOptimizationRemarkEmitter`, `MachineOptimizationRemarkAnalysis`.
- Debug metadata: `DILocalVariable`, `collectDebugValues()`.

Integration role:
- Pure analysis/reporting pass; preserves all.
- Uses `TargetFrameLowering::getFrameIndexReferenceFromSP()` when available so output reflects target-specific SP-relative addressing.

Risks:
- Variable-sized object ordering is intentionally approximate; comment says offsets are currently incorrect, so those are only forced to the end.
- Debug-slot mapping is reconstructed heuristically from stack-slot debug info plus store memoperands; incomplete debug data will under-report occupants.
- `getTypeString()` assumes all slots are classified; `Invalid` is unreachable.

Study notes:
- Good entry point for understanding LLVM frame-object taxonomy and remark emission patterns.
- The SP-relative offset abstraction matters for targets with scalable vectors or nontrivial frame lowering.
