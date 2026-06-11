# Research: sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.cpp

Source group: `group-006284-1abc35bfb956`
Grouped report: `Docs/researches/groups/group-006284-1abc35bfb956_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.cpp`

- Purpose: implements the instruction-reference LiveDebugValues algorithm. It reconstructs two SSA-like problems after register allocation: `machine location -> value` and `debug variable -> value`, then re-materializes concrete `DBG_VALUE`/`DBG_VALUE_LIST` instructions where a variable’s desired value still has a valid machine location.
- Important symbols:
  - `TransferTracker`: final emission layer. Tracks active variable locations inside a block, records transfers/clobbers, handles use-before-def recovery, and emits new debug instructions.
  - `MLocTracker`: models tracked registers/spill slots as dense `LocIdx -> ValueIDNum` tables; handles reg defs, regmasks, spill-slot tracking, and `emitLoc`.
  - `InstrRefBasedLDV`: orchestration class. Builds machine transfer functions, solves dataflow, resolves `DBG_INSTR_REF` and `DBG_PHI`, computes lexical-scope-local variable propagation, then emits transfers.
  - LLVM CLI knobs: `emulate-old-livedebugvalues` changes behavior toward legacy VarLoc semantics; `livedebugvalues-max-stack-slots` caps tracked spill slots to contain memory use.
- Dependencies/configuration:
  - Heavy dependence on LLVM CodeGen IR: `MachineFunction`, `MachineInstr`, `MachineBasicBlock`, `MachineDominatorTree`, `LexicalScopes`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetFrameLowering`, `TargetLowering`.
  - Uses `IDFCalculatorBase` and `SSAUpdaterImpl` to place/eliminate PHIs and to repair `DBG_PHI`/`DBG_INSTR_REF` SSA after CFG/codegen changes.
  - Entry-value emission is gated by `ShouldEmitDebugEntryValues` and further constrained by parameter-ness, non-inlined scope, expression shape, and register suitability.
- Integration role:
  - `ExtendRanges` is the main entrypoint called by the pass wrapper. It does setup, builds machine-value flow (`produceMLocTransferFunction`, `buildMLocValueMap`), collects variable defs into `VLocTracker`, solves scope-local variable flow (`buildVLocValueMap` / `depthFirstVLocAndEmit`), then inserts final debug instructions with `emitTransfers`.
  - Handles both plain `DBG_VALUE` and `DBG_INSTR_REF`; `DBG_PHI` is treated as metadata describing logical value merges rather than executable PHIs.
- Risks/edge cases:
  - Many correctness assumptions are target-sensitive: spill detection relies on single memoperands / fixed-stack pseudo values, subregister size-offset metadata, and “plain” spill/restore recognizers.
  - Several deliberate fallbacks lose precision: unsupported spill offsets emit undef, unresolved `DBG_PHI`/instr-ref lookups become optimized-out, excessive stack slots stop being tracked, conflicting joins drop locations.
  - Packed identifiers (`ValueIDNum`, `LocIdx`) impose hard bit-width limits on block count, instruction index, and location count.
  - Subtle behavior depends on artificial blocks, RPO ordering, dominance, and block-number `0` as entry/live-in PHI convention.
- Study notes:
  - Read in this order: `ExtendRanges` -> `produceMLocTransferFunction` -> `buildMLocValueMap` -> `buildVLocValueMap` -> `depthFirstVLocAndEmit` -> `TransferTracker`.
  - Keep the terminology straight: machine value != variable value; machine location != variable location.
  - `resolveDbgPHIsImpl` is a self-contained “mini SSA repair” path worth isolating when debugging instr-ref failures.
