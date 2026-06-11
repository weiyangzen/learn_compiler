# Research: sources/llvm-project/llvm/lib/CodeGen/LiveRegMatrix.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveRegMatrix.cpp`
- Purpose: live-register interference matrix used by register allocators to test whether a virtual interval can be assigned to a physical register.
- Important symbols/configuration: legacy/new PM wrappers, `init`, `assign`, `unassign`, `checkRegMaskInterference`, `checkRegUnitInterference`, `checkInterference`, `checkInterferenceLanes`, `query`, `getOneVReg`, debug `isValid`. Statistics: `NumAssigned`, `NumUnassigned`.
- Dependencies: `LiveIntervals`, `VirtRegMap`, `LiveIntervalUnion`, `TargetRegisterInfo`, `RegisterCoalescer`’s `CoalescerPair`, lane-mask/regunit iteration.
- Integration role: main fast interference oracle for allocators. It combines three checks: regmask clobbers, fixed physical-unit interference, and virtual-vs-virtual union overlap.
- Risks: caching is subtle. The comments explicitly call out query identity hazards for stack-allocated temporary `LiveRange`s; bypassing the cache in some overloads is a correctness workaround.
- Study notes: `foreachUnit` is the key abstraction: whole-range vs subrange/lane-aware handling is centralized there. `checkInterference` shows the intended check ordering.
