# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SwiftErrorValueTracking.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SwiftErrorValueTracking.h`
- Purpose: limited mem2reg-style tracker for `swifterror` values, promoting special memory values into vregs across machine basic blocks.
- Important symbols: `SwiftErrorValueTracking`, maps `VRegDefMap`, `VRegUpwardsUse`, `VRegDefUses`, function-level `SwiftErrorArg`/`SwiftErrorVals`, and workflow methods `setFunction`, `getOrCreateVReg*`, `createEntriesInEntryBlock`, `propagateVRegs`, `preassignVRegs`.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, IR `Function`/`Instruction`/`Value`, and target lowering/instr-info.
- Integration role: preserves Swift ABI `swifterror` semantics while shifting representation from memory to registers, synthesizing copies/phis as needed over CFG edges.
- Risks: keyed maps combine machine blocks and IR values, so consistency across lowering phases matters. The comment says only one `swifterror` argument is allowed; code assumes that invariant.
- Study note: this is specialized ABI support, not a generic SSA promotion pass.
