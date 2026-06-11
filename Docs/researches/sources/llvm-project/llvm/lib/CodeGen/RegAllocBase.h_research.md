# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocBase.h

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocBase.h`
- Purpose: declares the abstract register-allocation base class and its extension points.
- Important symbols:
  - Core state: `TRI`, `MRI`, `VRM`, `LIS`, `Matrix`, `RegClassInfo`.
  - Hooks: `spiller()`, `enqueueImpl`, `dequeue`, `selectOrSplit`, `aboutToRemoveInterval`.
  - Driver APIs: `init`, `allocatePhysRegs`, `postOptimization`, `cleanupFailedVReg`, `enqueue`, `getErrorAssignment`.
  - State helpers: `DeadRemats`, `FailedVRegs`, `shouldAllocateRegister`.
- Configuration/behavior:
  - Optional `RegAllocFilterFunc` lets callers skip allocating selected virtual registers.
  - `DeadRemats` postpones deletion of dead rematerialized defs until allocation completes, preserving remat expressions for siblings.
- Dependencies:
  - `MachineRegisterInfo`, `RegisterClassInfo`, `RegAllocCommon.h`, small set containers.
- Integration role:
  - Encodes the contract between allocator frontends and the shared allocator loop.
  - Used by legacy machine-function passes implementing concrete allocators.
- Risks:
  - The header makes `selectOrSplit` responsible for forward progress; broken subclasses can loop or thrash.
  - `shouldAllocateRegister` filtering must remain consistent with downstream MIR rewriting expectations.
- Study notes:
  - This file is the conceptual map for the allocator architecture; read it before the concrete allocators.
