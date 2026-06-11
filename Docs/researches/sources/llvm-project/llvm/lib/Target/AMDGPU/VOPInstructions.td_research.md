# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOPInstructions.td

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPInstructions.td`
- Purpose: Core AMDGPU VOP infrastructure file. It defines common pseudo/real instruction classes, VOP3/SDWA/DPP/DPP8 encodings, pattern generators, and metadata tables, then includes the VOPC/VOP1/VOP2/VOP3/VOP3P/VOPD instruction files.
- Important symbols:
  - `LetDummies`, `VOP`, `VOP_Pseudo`, `VOP_Real`, `VOP3_Pseudo`, `VOP3_Real`: the base class hierarchy used across all vector op families.
  - Encoding classes: `VOP3a*`, `VOP3e*`, `VOP3be*`, `VOP3Pe*`, `VOP_SDWA*`, `VOP_DPP*`, `VOP3_DPP*`, `VOP_DPP8*`.
  - Pattern builders: `getVOP3ModPat`, `getVOP3OpSelPat`, `getVOP3ClampPat`, `getVOP3MAIPat`, `VOPPatGen`, `VOPPatOrNull`.
  - Feature/profile wrappers: `VOP3Features`, `VOP3_Profile*`, `VOP3Inst*`, and many per-generation “Realtriple” multiclasses.
  - Generated metadata tables: `VOP1InfoTable`, `VOP2InfoTable`, `VOP3InfoTable`, `VOPC64DPPTable`, `VOPTrue16Table`, `DPMACCInstructionTable`.
- Dependencies and integration:
  - Central dependency hub for AMDGPU TableGen; downstream files consume these classes to define actual instructions.
  - Includes the family-specific files at the end, so this file is effectively the assembly point for VOP instruction generation.
- Configuration/detail notes:
  - Encodings vary materially across GFX6/7, VI, GFX10, GFX11/12/13, true16/fake16, FP8 byte-select, MAI/WMMA-like packed paths, and DPP/DPP8/SDWA forms.
  - `PostEncoderMethod` is selectively attached for operand-hole repair or no-dst postprocessing.
  - `ClassPat` helpers wire `is_fpclass` DAG nodes to VOPC class instructions.
- Risks:
  - This is a high-complexity foundational file; bitfield placement or predicate mistakes propagate widely.
  - Many behaviors are encoded through boolean profile flags, so cross-feature interactions are hard to reason about locally.
  - Generic tables depend on class naming conventions and fields staying stable.
