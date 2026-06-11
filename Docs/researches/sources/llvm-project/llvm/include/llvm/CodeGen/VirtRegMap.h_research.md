# Research: sources/llvm-project/llvm/include/llvm/CodeGen/VirtRegMap.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/VirtRegMap.h`
Purpose: defines `VirtRegMap`, the data structure register allocators and rewriters use to map virtual registers to physical registers, stack slots, split ancestry, and AMX shapes. Important symbols/configuration: `Virt2PhysMap`, `Virt2StackSlotMap`, `Virt2SplitMap`, `Virt2ShapeMap`; APIs like `assignVirt2Phys`, `assignVirt2StackSlot`, `setIsSplitFromReg`, `getOriginal`; and pass wrappers `VirtRegMapWrapperLegacy`, `VirtRegMapAnalysis`, `VirtRegMapPrinterPass`, `VirtRegRewriterPass`. Dependencies include `MachineFunctionPass`, `TargetRegisterInfo`, `TileShapeInfo`, machine pass managers, and `IndexedMap`. Integration role: central RA handoff structure between allocation and post-allocation MIR rewriting. Risks/study notes: the map’s semantics are slightly nontrivial because a split vreg may have both physreg and stack-slot state; the AMX shape propagation on splits is a noteworthy target-specific extension that consumers must preserve.
