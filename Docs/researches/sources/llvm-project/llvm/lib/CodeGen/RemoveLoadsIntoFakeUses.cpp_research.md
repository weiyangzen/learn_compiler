# Research: sources/llvm-project/llvm/lib/CodeGen/RemoveLoadsIntoFakeUses.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RemoveLoadsIntoFakeUses.cpp`
- Purpose: late MIR cleanup pass that removes reloads whose only meaningful consumers are `FAKE_USE` debug-preservation instructions, on the basis that the spilled value remains recoverable from the stack.
- Important symbols: `RemoveLoadsIntoFakeUses::run`, legacy/new PM wrappers, `NumLoadsDeleted`/`NumFakeUsesDeleted`; reverse walk per block tracks `RegFakeUses` plus `LiveRegUnits` for physreg liveness.
- Dependencies/configuration: requires `MF.useDebugInstrRef()` and `MF.hasFakeUses()`, preserves CFG, and declares `NoVRegs`; uses `MachineInstr::getRestoreSize(TII)` to identify reloads of spilled registers.
- Integration role: designed to run immediately before `LiveDebugValues`; it intentionally does not run for VarLoc-based LDV because removing restored values could invalidate DBG_VALUEs there.
- Risks: logic is physreg-oriented and relies on late-regalloc invariants; it only deletes reloads when at least one matching `FAKE_USE` is present, leaving other dead reloads untouched by design to avoid unrelated side effects.
- Study notes: the key subtlety is that `FAKE_USE`s are tracked separately from `LivePhysRegs`, so a reload live only for fake uses looks dead to normal liveness and becomes deletable.
