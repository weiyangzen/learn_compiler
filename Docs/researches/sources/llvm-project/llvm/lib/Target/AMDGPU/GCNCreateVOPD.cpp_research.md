# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNCreateVOPD.cpp

Source group: `group-006448-b283d6213cd6`
Grouped report: `Docs/researches/groups/group-006448-b283d6213cd6_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNCreateVOPD.cpp`

- Purpose: a machine pass that fuses adjacent VALU instructions into a single VOPD instruction on hardware that supports dual-issue VOPD, restricted here to wave32.
- Important symbols/config:
  - `GCNCreateVOPD::VOPDCombineInfo` stores the two source instructions plus whether the pair uses the VOPD3 form.
  - `run(MachineFunction&)` scans each block for adjacent non-debug instruction pairs and calls `tryMatchVOPDPair`; matches are queued before rewriting.
  - `doReplace` computes the final opcode via `AMDGPU::getVOPDOpcode`, `getVOPDFull`, and encoding-family lookup, then builds the combined instruction, copies dst/src operands in component order, adds per-source modifiers, handles VOPD3-specific fields, fixes implicit operands, and erases the originals.
  - Special case: `V_CNDMASK_B32_e32` in VOPD3 form gets an added `VCC_LO` operand.
- Dependencies/integration:
  - Depends on `GCNVOPDUtils.h` for pairing/mapping logic, `SIInstrInfo` for operand queries and legality, and AMDGPU base-info helpers for encoding-family/opcode tables.
  - The header comment notes it expects `shouldCombineVOPD` in the post-RA scheduler to place candidates back-to-back; this pass is the final materialization step.
  - Exposes both legacy and new pass-manager entry points; preserves CFG only.
- Risks:
  - Fusion is adjacency-based. Any scheduling change that separates a legal pair prevents formation.
  - Candidate collection happens before mutation, which avoids iterator invalidation but assumes the queued `MachineInstr*` remain valid until replacement.
  - Correctness depends on table-driven operand ordering from `getVOPDInstInfo`; mismatches there would build malformed fused instructions.
  - Limited scope: no attempt to search beyond immediate neighbors, no wave64 support, and only pairs recognized by `tryMatchVOPDPair`.
- Study notes:
  - Read `run` first to see pass placement/selection, then `doReplace` to understand how two component instructions are serialized into one MC-level VOPD form.
  - The pass is mostly a thin table-driven assembler/rebuilder layer; legality and pairing intelligence live in shared VOPD utilities.
