# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocBasic.h

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocBasic.h`
- Purpose: declares the simple `RABasic` allocator and its queue policy.
- Important symbols:
  - `CompSpillWeight`: priority-queue comparator on `(weight, reg)` for deterministic ordering.
  - `RABasic` members: `MF`, `SpillerInstance`, `Queue`, `UsableRegs`.
  - Overrides: `enqueueImpl`, `dequeue`, `selectOrSplit`, `runOnMachineFunction`, `spiller`, `releaseMemory`.
- Configuration/behavior:
  - Requires `NoPHIs`; clears `IsSSA`.
  - Uses a `std::priority_queue` of `LiveInterval*`, prioritizing heavier spill weights first.
- Dependencies:
  - `RegAllocBase`, `LiveRangeEdit`, `MachineFunctionPass`, `Spiller`.
- Integration role:
  - Thin adapter that plugs basic heuristics into the shared allocator driver.
- Risks:
  - `UsableRegs` is declared scratch state here but not used in visible code, so it may be historical or used elsewhere in omitted implementation evolution.
- Study notes:
  - The header reinforces that `RABasic` is intentionally a benchmark/baseline allocator, not a production-quality one.
