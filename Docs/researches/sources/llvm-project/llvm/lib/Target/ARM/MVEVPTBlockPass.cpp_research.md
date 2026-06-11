# Research: sources/llvm-project/llvm/lib/Target/ARM/MVEVPTBlockPass.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVEVPTBlockPass.cpp`
Purpose: post-regalloc `MachineFunctionPass` that inserts concrete MVE VPT/VPST block instructions around already-predicated MVE instructions.

Important symbols/configuration:
- Requires `NoVRegs`, so it runs after register allocation.
- Main entry: `InsertVPTBlocks`.
- Helpers:
  - `findVCMPToFoldIntoVPST` finds a preceding VCMP that can become a VPT-form compare.
  - `StepOverPredicatedInstrs` scans candidate predicated runs.
  - `CreateVPTBlock` maximizes VPT block size, including VPNOT removal/Then-Else expansion.
  - `IsVPRDefinedOrKilledByBlock` protects VPNOT elimination legality.

Dependencies:
- Uses `Thumb2InstrInfo`, `TargetRegisterInfo`, ARM VPT predicate helpers, bundle utilities, and MVE opcode mappings like `VCMPOpcodeToVPT`.

Integration role:
- Finalizes MVE predication structure into bundled VPT regions once physical registers exist.
- Opportunistically folds VCMP into the VPT header and removes certain VPNOT instructions to enlarge 4-instruction VPT blocks.

Risks:
- The pass assumes input predicates are `Then`/`None`; `Else` at entry is asserted as unexpected.
- VPNOT removal is only allowed when later instructions define/kill `VPR`; otherwise semantics could change.
- Folding a VCMP requires no intervening redefinitions of compare operands.

Study notes:
- This file is the machine-level analogue of Thumb IT block formation, but for MVE vector predication.
- The interesting optimization is not just insertion; it is VPT block growth by absorbing VPNOT-separated else-path instructions.
