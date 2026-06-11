# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.h

Source group: `group-006310-5d171e0147b3`
Grouped report: `Docs/researches/groups/group-006310-5d171e0147b3_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.h`

`SelectionDAGBuilder` is the main target-independent IR-to-SelectionDAG lowering interface. This header defines the builder’s state, lowering entrypoints, deferred-work queues, debug-info tracking, switch/statepoint helpers, and the `RegsForValue` ABI/register marshalling helper used while bridging LLVM IR values to DAG nodes and machine registers.

Important symbols and configuration:
- `SelectionDAGBuilder`: owns per-basic-block lowering state such as `CurInst`, `NodeMap`, `PendingLoads`, `PendingExports`, `PendingConstrainedFP`, `PendingConstrainedFPStrict`, `SDNodeOrder`, `HasTailCall`, `SPDescriptor`, and various analysis/context pointers (`BatchAA`, `AC`, `LibInfo`, `TTI`, `GFI`).
- Debug-info handling is a major concern here: `DanglingDebugInfo`, `DanglingDebugInfoMap`, `AssignmentTrackingEnabled`, plus APIs like `addDanglingDebugInfo`, `resolveDanglingDebugInfo`, `salvageUnresolvedDbgValue`, `handleDebugValue`, and `EmitFuncArgumentDbgValue`.
- Control/memory ordering is explicit: `getMemoryRoot`, `getFPOperationRoot`, `getRoot`, `getControlRoot`, `updateRoot`, and `pushFPOpOutChain` enforce when deferred chains must be flushed.
- Lowering surface is broad: per-instruction visitors (`visitLoad`, `visitStore`, `visitCall`, `visitSwitch`, `visitConstrainedFPIntrinsic`, `visitVectorPredicationIntrinsic`, etc.), call lowering (`LowerCallTo`, `populateCallLoweringInfo`, `lowerInvokable`), deopt/statepoint lowering (`StatepointLoweringInfo`, `LowerAsSTATEPOINT`, `LowerStatepoint`), and EH helpers (`lowerStartEH`, `lowerEndEH`).
- `RegsForValue` packages legalized value types, assigned register types/counts, optional ABI-sensitive calling convention state, and copy helpers (`getCopyFromRegs`, `getCopyToRegs`, `AddInlineAsmOperands`).

Dependencies and integration role:
- Heavily coupled to LLVM CodeGen and IR layers: `SelectionDAG`, `SelectionDAGNodes`, `TargetLowering`, `FunctionLoweringInfo`, `SwitchLoweringUtils`, `StatepointLowering`, `MachineBasicBlock`, debug metadata types, GC intrinsics, and calling-convention machinery.
- `SDAGSwitchLowering` adapts generic switch lowering to SelectionDAG block/successor construction.
- This header is the coordination point between IR visitation, target lowering hooks, debug record production, EH/statepoint lowering, and register/export plumbing for cross-block values.

Risks:
- Correctness depends on subtle ordering invariants between pending loads, FP ops, exports, calls, and terminators; misuse of the root-flushing APIs can silently misorder side effects.
- Debug-info salvage/dangling resolution is complex and cross-basic-block aware; it is easy for behavior to drift from actual value availability.
- Tail-call lowering is stateful (`HasTailCall`) and can invalidate assumptions about further node creation in a block.
- The class is large and highly coupled; behavior is distributed across many `.cpp` files, so interface changes here likely have wide impact.

Study notes:
- Read this as the map of lowering responsibilities, not the implementation details.
- Follow these clusters first: root/chain management, debug-info flow, call/statepoint lowering, and `RegsForValue`.
- The comment on `clearDanglingDebugInfo` is important: debug records may intentionally survive a block boundary to be resolved around PHIs.
