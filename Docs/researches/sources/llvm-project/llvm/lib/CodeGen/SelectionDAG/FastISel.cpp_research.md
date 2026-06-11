# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp

Source group: `group-006304-5b57a127eb04`
Grouped report: `Docs/researches/groups/group-006304-5b57a127eb04_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp`
Purpose: target-independent core of `FastISel`, LLVM’s fast but intentionally limited IR-to-MachineInstr path for `-O0`. It emits simple instructions directly, falls back cleanly to SelectionDAG when types/ops/calling-convention details exceed its coverage, and does some cheap compile-time-friendly canonicalization.

Important symbols/configuration:
- `startNewBlock`, `finishBasicBlock`, `flushLocalValueMap`, `recomputeInsertPt`, `removeDeadCode`, `removeDeadLocalValueCode`: manage the “local value area” where transient materializations are inserted, then prune dead vregs if fast isel later bails out.
- `getRegForValue`, `materializeRegForValue`, `materializeConstant`, `lookUpRegForValue`, `updateValueMap`: central SSA/value-to-vreg mapping logic, split between cross-block `FuncInfo.ValueMap` and block-local `LocalValueMap`.
- `selectInstruction` is the main dispatcher. It tries target-independent selection via `selectOperator`, then target hooks via `fastSelectInstruction`, and rewinds emitted code on failure.
- `selectBinaryOp`, `selectGetElementPtr`, `selectCall`, `selectIntrinsicCall`, `selectCast`, `selectBitCast`, `selectFreeze`, `selectFNeg`, `selectExtractValue`: visible generic selectors.
- Call/intrinsic lowering helpers: `lowerCallTo`, `lowerCallOperands`, `selectStackmap`, `selectPatchpoint`, `selectXRayCustomEvent`, `selectXRayTypedEvent`.
- Extensible target hooks default to failure: `fastLowerArguments`, `fastLowerCall`, `fastLowerIntrinsicCall`, `fastEmit_*`.
- Statistics: `NumFastIselSuccessIndependent`, `NumFastIselSuccessTarget`, `NumFastIselDead`.

Dependencies:
- Deeply tied to `FunctionLoweringInfo`, `MachineFunction`/`MachineBasicBlock`/`MachineInstr`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetLowering`, `TargetRegisterInfo`, `DataLayout`, and LLVM IR classes.
- Uses `StackMaps`/`PatchPointOpers` ABI metadata, debug metadata lowering, and branch probability info.
- Relies on target backends to implement actual machine opcode selection through `fastEmit_*`, `fastLower*`, and `fastSelectInstruction`.

Integration role:
- Sits between IR and machine IR for the fast-selection path; cooperates with `FunctionLoweringInfo` state and must leave machine CFG/debug/PHI state consistent even on partial failure.
- Shares conventions with SelectionDAG lowering so fallback can re-handle unsupported instructions without semantic loss.
- Handles special ABI-sensitive pseudo ops (`STACKMAP`, `PATCHPOINT`, XRay patchable calls) directly when practical.

Risks:
- Coverage is intentionally partial: illegal/non-simple types, vector GEPs, dynamic allocas, many operand bundles, constrained inline asm, and some calling-convention cases force fallback.
- Correctness depends on careful rollback of dead local code and PHI updates; stale local materializations or reg fixups would be subtle backend bugs.
- Some transforms are intentionally cheap and local (`sdiv exact` by power-of-two to shift, `urem pow2` to `and`); target legality or edge-case mismatches would be easy places to study.
- Debug lowering has multiple modes (`DBG_VALUE` vs `DBG_INSTR_REF`) and explicitly drops info in unsupported situations.

Study notes:
- Read `selectInstruction` first, then `getRegForValue`/`materialize*` to understand value lifetime and fallback behavior.
- `fastEmit_ri_` is a key helper: it tries immediate forms first, then materializes constants and retries as register-register.
- PHI handling is deferred through `FuncInfo.PHINodesToUpdate`; local value cleanup must account for those pseudo-uses.
- The file mixes target-independent policy with target hook boundaries; that split defines what each backend must provide for FastISel support.
