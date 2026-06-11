# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.td

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.td`
Purpose: TableGen source defining R600 physical registers, subregister-bearing vector registers, special registers, and register classes. Important symbols: `R600RegWithChan` channel encoding, temporary registers `T0..T127_[XYZW/XYZW/XY]`, constant-cache banks `KC0/KC1`, PV/literal/predicate/address special regs, and classes like `R600_TReg32_*`, `R600_Reg32`, `R600_Reg128`, `R600_Reg64`, `R600_LDS_SRC_REG`; it is ABI/binary-relevant because `HWEncoding` embeds selector/channel layout. Integration/risk: register-class membership controls packetizer/scheduler/legalization behavior; note a visible typo-like name duplication `OQBP : R600Reg<"OQAP", 222>` that is worth validating against generated outputs.
