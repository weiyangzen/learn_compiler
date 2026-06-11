# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.cpp

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.cpp`
- Purpose: small shared AMDGPU instruction-info utilities used outside per-subtarget instruction classes.
- Important symbols:
  - `AMDGPU::getIntrinsicID(const MachineInstr &)` extracts the intrinsic ID operand from `G_AMDGPU_INTRIN_*` pseudo opcodes by reading the operand after explicit defs.
  - `AMDGPU::isUniformMMO(const MachineMemOperand *)` classifies machine memory operands as uniform.
- Dependencies/configuration:
  - Uses `MachineInstr`, `MachineMemOperand`, IR `Value`/`Instruction`/`Argument`, and AMDGPU address-space constants.
  - Uniformity sources recognized here: constant-pool/stack/GOT/jump-table pseudo values, `UndefValue`/`Constant`/`GlobalValue`, constant 32-bit address space, SGPR-passed arguments, and instructions tagged with `"amdgpu.uniform"` metadata.
- Integration role: shared backend predicate helpers for legality, scheduling, or lowering decisions that need a cheap uniform-memory test or intrinsic ID extraction at machine level.
- Risks:
  - `isUniformMMO` returns false for unknown pointers and only trusts a narrow set of proofs; that avoids unsoundness but may leave optimization on the table.
  - Uniformity-by-metadata is only as sound as upstream metadata producers.
- Study notes:
  - The comment notes `isUniformMMO` overlaps conceptually with TTI/source-of-divergence logic; this duplication is intentional but a maintenance hotspot.
  - Treating `UndefValue` as kernel input is a backend convention visible only from this code.
