# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.cpp

Source group: `group-006448-b283d6213cd6`
Grouped report: `Docs/researches/groups/group-006448-b283d6213cd6_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.cpp`

- Purpose: a machine optimization pass that folds `V_MOV_*_dpp` lane-permute moves into DPP-capable VALU users so the DPP transform becomes an operand modifier instead of a standalone instruction. If every use cannot be rewritten, it rolls the whole sequence back.
- Important symbols/config:
  - `combineDPPMov` is the main driver. It validates the DPP move, checks EXEC stability, inspects `row_mask`/`bank_mask`/`bound_ctrl`, computes whether bound-control-zero can be preserved (`CombBCZ`), walks all uses, and either rewrites all of them or aborts.
  - `getOldOpndValue` traces the `old` operand back through simple defs (`IMPLICIT_DEF`, `COPY`, `V_MOV_B32/B64`) to distinguish undef, immediate identity values, or non-combinable values.
  - `isShrinkable` allows a VOP3 use to be shrunk to its e32 form before forming DPP, but only when modifiers are default-safe and no live `sdst` users would be lost.
  - `getDPPOp` chooses the DPP opcode, preferring DPP32 or a shrink target, then falling back to VOP3DPP/DPP64 when supported.
  - `createDPPInst` does the actual reconstruction of the destination, old/src operands, modifiers, op_sel constraints, clamp/omod/byte_sel/bitop3 fields, DPP control fields, and legality checks.
  - `isIdentityValue` encodes the algebraic identity constants required when reusing `src1` as the “old” value for non-BCZ combines.
- Dependencies/integration:
  - Uses `SIInstrInfo`, `MachineRegisterInfo`, subtarget feature checks (`hasDPP`, `hasVOP3DPP`, `hasDPALU_DPP`), legality helpers like `isOperandLegal`, and AMDGPU-specific analysis utilities such as `execMayBeModifiedBeforeAnyUse`.
  - The pass requires SSA (`getRequiredProperties`) and preserves CFG. It has both legacy and new PM wrappers.
  - For unsupported 64-bit DPP cases, it falls back to `expandMovDPP64` and then tries to combine the split pieces.
- Risks:
  - All-or-nothing semantics are deliberate: one bad use causes rollback of all speculative rewritten instructions.
  - The pass is conservative around EXEC changes, physical registers, duplicate same-instruction uses, non-default modifiers, `op_sel`/`op_sel_hi`, and unsupported DPP controls. That protects correctness but can reduce coverage.
  - `REG_SEQUENCE` forwarding and subregister handling are subtle; mis-tracking subregs or register classes would create illegal combined instructions.
  - The legality check happens after building the candidate instruction, which works but shows the API is not ideal and makes the failure path more delicate.
- Study notes:
  - The file header gives the key combining rules; then map them to the `CombBCZ` and identity-value branches in `combineDPPMov`.
  - The two `createDPPInst` overloads separate policy from instruction construction: one decides how to map the old value, the other serializes the final operand list.
  - Reverse BB traversal matters because the pass rewrites use chains rooted at a DPP move and may erase multiple instructions.
