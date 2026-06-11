# Research: sources/llvm-project/llvm/lib/CodeGen/MIRVRegNamerUtils.h

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRVRegNamerUtils.h`
- Purpose: declares `VRegRenamer`, the reusable abstraction behind MIR virtual-register renaming. The interface exposed here is intentionally small: construct with `MachineRegisterInfo`, then call `renameVRegs(MBB, BBNum)`.
- Important symbols: nested `NamedVReg` pairs a `Register` with a desired string name; private helpers mirror the `.cpp` implementation: `getInstructionOpcodeHash`, `getVRegRenameMap`, `doVRegRenaming`, `createVirtualRegister`, `createVirtualRegisterWithLowerName`, and `renameInstsInMBB`.
- Integration/risk/study notes: the contract says names follow `bb<BBNum>_hash_<collision_count>` semantics, so users should treat names as diagnostics/canonicalization aids, not stable ABI. The header shows that renaming is block-local and stateful via `CurrentBBNumber`, which matters when studying MIR canon passes that need reproducible numbering.
