# Research: sources/llvm-project/llvm/lib/CodeGen/LiveIntervalCalc.cpp

Source group: `group-006285-0d865f9ccfcd`
Grouped report: `Docs/researches/groups/group-006285-0d865f9ccfcd_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervalCalc.cpp`
Purpose: computes a `LiveInterval` from machine operands by creating minimal defs first and then extending them to uses, with optional subregister/lane tracking.

Important symbols/configuration:
- File-local `createDeadDef(...)` helper creates one-slot dead definitions at the instruction’s register slot.
- `LiveIntervalCalc::calculate` is the top-level entry: scan defs/reads, optionally refine/create subranges, remove empty subranges, then extend to uses.
- `constructMainRangeFromSubranges` rebuilds the main range after per-lane subranges are computed.
- `extendToUses` handles kill-flag clearing, PHI-operand placement at predecessor block ends, tied early-clobber uses, and lane filtering.

Dependencies:
- Depends on `MachineRegisterInfo`, `SlotIndexes`, `MachineDominatorTree`, `TargetRegisterInfo`, and `LaneBitmask`.
- Relies on other `LiveIntervalCalc` methods not shown here, especially `extend(...)` and the live-out map reset.

Integration role:
- This is the interval builder used by `LiveIntervals`; it produces the live ranges that later passes mutate or query.
- Its output directly feeds `LiveDebugVariables` vreg-liveness reasoning and the generic `LiveInterval` utilities in the adjacent file.

Risks:
- Subrange handling is easy to misread: partial defs can imply main-range uses while being excluded from specific subranges.
- Tied early-clobber handling is delicate because uses do not carry their own early-clobber flag.
- `extendToUses` clears kill flags up front, so later passes must reconstruct them.

Study notes:
- The visible algorithm is “defs first, uses second”; nothing here tries to infer defs from use-only liveness.
- PHI uses are modeled at predecessor end slots, which is a recurring LLVM live-range convention worth remembering.
- When subranges exist, the main range is not independently maintained; it is reconstructed from the lane-specific ranges.
