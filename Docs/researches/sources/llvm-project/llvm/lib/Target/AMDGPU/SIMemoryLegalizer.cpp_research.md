# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIMemoryLegalizer.cpp

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMemoryLegalizer.cpp`
- Purpose: implements AMDGPU machine-level memory-model legalization. It interprets machine memory operands and sync scopes, then inserts cache-control bits, waits, invalidations, writebacks, and fence expansions appropriate for each GPU generation.
- Important symbols:
  - `SIMemOp`, `Position`, `SIAtomicScope`, `SIAtomicAddrSpace`: core enums for operation kind, insertion side, abstract scope, and address-space domain.
  - `SIMemOpInfo`: canonical decoded memory-ordering description for one machine instruction, including ordering/failure ordering, scope, ordering-vs-instruction address spaces, volatility, nontemporal, last-use, cooperative atomic, and workgroup→wavefront demotion.
  - `SIMemOpAccess`: decodes `MachineMemOperand`s and pseudo fence operands into `SIMemOpInfo`; handles scope/address-space refinement and unsupported-diagnostic reporting.
  - `SICacheControl` hierarchy:
    - `SIGfx6CacheControl` for pre-GFX10
    - `SIGfx10CacheControl` for GFX10/11
    - `SIGfx12CacheControl` for GFX12+
  - `SIMemoryLegalizer`: expands loads, stores, fences, cmpxchg/rmw, and LDS DMA, and removes processed atomic pseudo instructions.
- Dependencies/config:
  - Depends on `AMDGPUMachineModuleInfo`, `GCNSubtarget`, AMDGPU target parser/addr-space enums, machine pass infrastructure, `MemoryModelRelaxationAnnotations`, and MMRA metadata parsing.
  - Uses hidden CLI flag `amdgcn-skip-cache-invalidations` to suppress invalidate insertion.
  - Uses sync-scope IDs from `AMDGPUMachineModuleInfo` and instruction predicates from `SIInstrInfo`.
- Integration role:
  - This is a machine-function pass that lowers abstract atomic/volatile/nontemporal semantics into target-visible waits and cache-policy encodings.
  - It also unbundles memory bundles after post-RA scheduling before processing.
  - Handles legacy and new PM pass plumbing (`SIMemoryLegalizerLegacy`, `SIMemoryLegalizerPass`).
- Risks / sharp edges:
  - Behavior is highly generation-specific; correctness depends on subtarget predicates like `hasGFX940Insts`, `hasGFX1250Insts`, `isCuModeEnabled`, `hasINVWBL2WaitCntRequirement`, `hasVMemToLDSLoad`.
  - Missing MMOs cause conservative defaults (`SIMemOpInfo(ST)`), which may be correct but pessimizing.
  - There are explicit FIXME/TODO notes: buffer atomics missing MMO ordering, frontend hints for wait suppression, fence/address-space assumptions, and coupled behavior with `SIInsertWaitcnts`.
  - `MachineBasicBlock::iterator` validity is fragile enough that `finalizeStore` takes `MachineInstr&` due to iterator retargeting after insertions.
- Study notes:
  - The file has two conceptual halves:
    - decode phase: `SIMemOpAccess` normalizes machine-level memory semantics,
    - legalization phase: `SICacheControl` emits target-specific enforcement sequences.
  - GFX12 logic is materially different: explicit `GLOBAL_INV`/`GLOBAL_WB`, per-counter waits (`LOADCNT`, `STORECNT`, `DSCNT`), and scope encoded in `cpol`.
