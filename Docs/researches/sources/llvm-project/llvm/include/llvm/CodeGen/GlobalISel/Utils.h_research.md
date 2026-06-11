# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Utils.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Utils.h`
- Purpose: shared GlobalISel utility API spanning register-class constrainting, constant/value discovery, generic opcode helpers, vector splat recognition, simple constant folding, debug salvage, poison/undef reasoning, and cleanup helpers.
- Important symbols: constraint helpers (`constrainRegToClass`, `constrainOperandRegClass`, `constrainSelectedInstRegOperands`), constant discovery (`getIConstantVRegVal*`, `getFConstantVRegValWithLookThrough`, `getOpcodeDef`, `getDefIgnoringCopies`), split/extract helpers, `RegOrConstant`, `GIConstant`, `GFConstant`, and many predicate helpers like `isNullOrNullSplat`, `isConstantOrConstantVector`, `canCreatePoison`.
- Dependencies: depends on GlobalISel MIR concepts (`MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `GISelValueTracking`, `RegisterBankInfo`) plus analysis/reporting types such as `MachineOptimizationRemarkEmitter`.
- Integration role: this is the common utility surface consumed across legalization, combining, selection, and MIR cleanup; it centralizes small semantic queries that would otherwise be duplicated across passes.
- Risks/invariants: many helpers assume generic virtual registers, specific defining opcodes, or valid type relationships; callers must respect documented preconditions or expect null/`std::optional` failure. Several APIs deliberately look through copies/asserts/extensions, so they encode canonicalization assumptions important for optimization behavior.
- Study notes: the header is broad; best entry points are grouped by task: register constrainting, constant matching/folding, vector pattern recognition, dead-instruction erasure, and poison/undef classification.
