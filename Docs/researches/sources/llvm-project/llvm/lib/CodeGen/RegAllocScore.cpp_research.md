# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.cpp`
- Purpose: implements a scalar “quality” metric for generated register-allocation code by frequency-weighting copies, loads, stores, load+store ops, and rematerializations.
- Important symbols/config: hidden weights `regalloc-copy-weight`, `regalloc-load-weight`, `regalloc-store-weight`, `regalloc-cheap-remat-weight`, `regalloc-expensive-remat-weight`; `RegAllocScore::operator+=`, equality ops, `getScore`, and the two `calculateRegAllocScore` overloads.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineBlockFrequencyInfo`, and target `InstrInfo::isReMaterializable`.
- Integration role: this is evaluation/support infrastructure rather than allocator logic; it converts post-regalloc machine code into a numeric objective, likely for ML training or policy comparison.
- Risks: the metric is intentionally coarse and instruction-class based, so it ignores latency, register pressure, and target-specific spill complexity beyond block frequency; classification order matters (`isCopy` and remat checks happen before load/store checks).
- Study notes: the overload taking functional callbacks is the easiest unit-test seam and exposes the intended abstraction boundaries clearly.
