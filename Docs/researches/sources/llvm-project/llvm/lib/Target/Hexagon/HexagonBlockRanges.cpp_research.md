# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBlockRanges.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBlockRanges.cpp`
- Purpose: computes per-basic-block live and dead ranges for physical/virtual registers, including subregister expansion and regmask clobbers.
- Important symbols/config:
  - `IndexRange::overlaps/contains/merge` and `RangeList::unionize/subtract` implement interval algebra over abstract instruction positions.
  - `InstrIndexMap` assigns block-local indices to non-debug instructions and provides predecessor/successor index navigation.
  - `computeInitialLiveRanges`, `computeLiveMap`, `computeDeadMap` derive liveness and complementary dead ranges.
- Dependencies:
  - Uses `HexagonSubtarget`, `HexagonInstrInfo`, `TargetRegisterInfo`, `MachineBasicBlock`, `MachineRegisterInfo`, `MCSubRegIndexIterator`, and reserved-register information.
  - Relies on `expandToSubRegs` to normalize physical/virtual register references to comparable granularities.
- Integration role:
  - This is block-local liveness infrastructure for Hexagon backend analyses/transformations that need exact ranges rather than just live-in/live-out sets.
  - It treats non-allocatable register classes as reserved up front, which tailors generic liveness ideas to Hexagon backend constraints.
- Risks:
  - `InstrIndexMap::getIndex` is linear over the internal map; repeated lookups can be expensive in large blocks.
  - Range logic treats special sentinel indices (`Entry`, `Exit`, `None`) with custom ordering; correctness depends on these comparisons staying consistent.
  - Regmask clobber handling skips registers with subregs and assumes preservation can be inferred from leaf regs only.
- Study notes:
  - `computeInitialLiveRanges` is the core routine: it processes uses, defs, dead defs, and regmasks in one forward scan, then patches live-on-exit.
  - The debug printers are useful because the internal data structures are otherwise hard to inspect.
