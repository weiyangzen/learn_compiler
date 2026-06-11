# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/DSInstructions.td

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/DSInstructions.td`
- Purpose: TableGen source for AMDGPU DS/LDS/GDS instructions. It defines pseudo forms, real encodings across GFX generations, SelectionDAG patterns, mnemonic aliases, and generation-specific behavior for atomics, reads/writes, permutes, GWS, BVH stack ops, transpose loads, and newer barrier/async instructions.
- Core structure:
  - `DS_Pseudo` is the semantic template: common flags (`DS=1`, `LGKM_CNT=1`, `SchedRW=[WriteLDS]`, default `mayLoad/mayStore=1`), operand-shape booleans (`has_vdst`, `has_addr`, `has_data0/1`, `has_offset*`, `has_gds`, `has_m0_read`), and implicit `Uses` selection based on `M0`.
  - `DS_Real` maps a pseudo to 64-bit machine encoding fields (`vdst`, `gds`, `addr`, `data0/1`, `offset0/1`) and computes `acc` for AGPR/VGPR selection from operand classes.
  - Operand-shape helper classes (`DS_1A1D_NORET`, `DS_1A2D_RET`, `DS_1A_RET`, `DS_0A_RET`, `DS_GWS`, `DS_BVH_STACK`, etc.) encode common instruction families; multiclasses generate `_gfx9`, `_agpr`, `_t16`, and no-`M0` variants.
- Important configuration and symbols:
  - Subtarget predicates gate availability: `HasLDSFPAtomicAddF32`, `HasLdsAtomicAddF64`, `HasAtomicDsPkAdd16Insts`, `HasDsSrc2Insts`, `isGFX11Plus`, `isGFX12Plus`, `isGFX1250Plus`, `HasLdsBarrierArriveAtomic`, `HasTransposeLoadF4F6Insts`, `HasImageInsts`.
  - True16 handling is encoded with `True16Predicate`, `True16D16Table`, `_t16` pseudos, and D16-specific patterns.
  - DS compare-swap semantics split by generation: pre-GFX11 uses `DS_CMPST_*`; GFX11+ uses `DS_CMPSTORE_*` with operand order changes reflected later in patterns.
- Dependencies and integration role:
  - Depends heavily on AMDGPU backend TableGen infrastructure: `InstSI`, `SIMCInstr`, `GCNPat`, register operand classes (`VGPROp_*`, `AVLdSt_*`), predicate fragments, and helper metafunctions like `getEquivalentAGPROperand`, `OperandIsVGPR`, `getVregSrcForVT`.
  - Feeds both assembler/disassembler tables and instruction selection. The `TSFlags`, named operands, aliases, and encoding-family splits are directly consumed by MC/disassembler logic.
- Risks and sharp edges:
  - Many instruction names map to different real mnemonics by generation (`ds_write_*` vs `ds_store_*`, float min/max renamed to `*_num_*` on GFX12/13).
  - `m0` requirements are modeled via pseudo variants; using the wrong `_gfx9`/non-`_gfx9` form changes implicit uses and matching.
  - Compare-swap operand order differs across generations; selection patterns explicitly compensate for that.
  - AGPR/VGPR dual forms rely on `acc` and operand-class inference; mistakes here are encoding bugs, not just printing issues.
- Study notes:
  - Read in layers: `DS_Pseudo`/`DS_Real` first, then shape classes, then instruction `defm`s, then the pattern blocks, then the generation-specific real-encoding multiclasses at the end.
  - The end of file is the opcode map: if you need actual binary op values, start from `Base_DS_Real_*` and the `defm DS_* : DS_Real_*<op>` blocks.
