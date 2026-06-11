# Research: sources/llvm-project/llvm/lib/CodeGen/VirtRegMap.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/VirtRegMap.cpp`
- Purpose: owns virtual-to-physical and virtual-to-stack-slot mappings for register allocation, and performs the final rewrite from virtual registers to physical registers.
- Key symbols: `VirtRegMap`, `VirtRegMapAnalysis`, `VirtRegRewriter`, legacy/new PM wrappers, stats `NumSpillSlots` and `NumIdCopies`.
- Important mechanics: `VirtRegMap` manages mappings and spill-slot creation; `VirtRegRewriter::run` adds kill flags, computes MBB live-ins from live intervals, rewrites operands to physregs, handles subregister/super-register liveness edge cases, expands copy bundles, removes identity copies, and optionally clears all virtual-reg state plus emits final debug values.
- Dependencies/integration: deeply tied to `LiveIntervals`, `SlotIndexes`, `LiveRegMatrix`, `LiveStacks`, `LiveDebugVariables`, `MachineRegisterInfo`, and target register/frame info; it is the terminal RA rewrite stage and may set the `NoVRegs` machine-function property.
- Risks/study notes: subregister rewriting is the hardest part here, especially when subreg liveness tracking is on; correctness depends on maintaining implicit super kills/defs and live-in lane masks; `expandCopyBundle` detects aliasing cycles and can emit an error if bundle ordering cannot be linearized.
