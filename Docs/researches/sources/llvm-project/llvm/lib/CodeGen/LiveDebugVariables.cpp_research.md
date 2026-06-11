# Research: sources/llvm-project/llvm/lib/CodeGen/LiveDebugVariables.cpp

Source group: `group-006285-0d865f9ccfcd`
Grouped report: `Docs/researches/groups/group-006285-0d865f9ccfcd_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugVariables.cpp`
Purpose: implements the legacy `LiveDebugVariables` analysis that removes `DBG_VALUE`/`DBG_LABEL` instructions before register allocation, tracks variable locations through vregs, interval splitting, and spills, then re-emits debug instructions afterward.

Important symbols/configuration:
- `EnableLDV` command-line switch controls the whole pass.
- `STATISTIC(NumInsertedDebugValues, ...)` and `STATISTIC(NumInsertedDebugLabels, ...)`.
- `DbgVariableValue` is a compact interval-map payload: location numbers, indirect/list flags, and `DIExpression`. It deduplicates repeated locations and degrades 64+ unique locations to undef.
- `UserValue` owns per-variable-part location numbers plus a `LocMap` (`IntervalMap<SlotIndex, DbgVariableValue>`), and `UserLabel` tracks `DBG_LABEL`.
- `LiveDebugVariables::LDVImpl` manages collection, interval computation, regalloc updates (`splitRegister`, `splitPHIRegister`), and final emission.

Dependencies:
- Built on `LiveIntervals`, `SlotIndexes`, `VirtRegMap`, `MachineRegisterInfo`, `LexicalScopes`, `MachineDominatorTree`, and target instruction/register APIs.
- Uses `DebugVariable` identity keys plus DWARF/DIExpression metadata handling.

Integration role:
- Serves as LLVM’s classic debug-variable tracking pass around register allocation.
- Supports both normal variable-location mode and instruction-referencing mode: in instr-ref mode it mostly unlinks/stashes debug instructions and reinserts them later instead of tracking vreg locations through the full machinery.
- Provides both legacy pass-manager and new pass-manager entry points.

Risks:
- Partially overlapping fragments are explicitly not handled in `getUserValue`.
- Copy-based propagation skips subregister cases in `addDefsFromCopies`.
- Invalid `DBG_VALUE`s with dead or missing vreg intervals are converted to undef to avoid post-regalloc misplacement.
- Reinserting stashed debug instructions is best-effort when original slot positions disappear.
- `rewriteLocations` can collapse multiple vregs to one physical location, so expression/location-number remapping must remain consistent.

Study notes:
- The main flow is `collectDebugValues` -> `computeIntervals` -> regalloc-time `splitRegister` callbacks -> `emitDebugValues`.
- Distinguish location-number indirection from actual `MachineOperand`s; location numbers are what intervals carry, operands are rewritten later through `VirtRegMap`.
- `UserValue` equivalence classes are built by shared virtual registers, which is why `virtRegToEqClass` exists alongside `userVarMap`.
