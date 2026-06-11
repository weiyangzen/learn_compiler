# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOP3PInstructions.td

Source group: `group-006468-1450f05abe0c`
Grouped report: `Docs/researches/groups/group-006468-1450f05abe0c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOP3PInstructions.td`

Defines the AMDGPU backend’s TableGen model for `VOP3P`-encoded instructions, including packed ALU ops, dot-product ops, MFMA/SMFMAC matrix instructions, WMMA/SWMMAC families, and their real encodings across GFX8 through GFX13. The file is both an ISA catalog and a lowering/selection layer: it describes operand/register profiles, pseudo instructions, SelectionDAG patterns, subtarget gating, asm syntax, and opcode-to-bits mappings.

Important symbols and structure:
- `VOP3P_Profile`, `VOP3P_Mix_Profile`, `VOP3P_Mix_Profile_t16` extend the generic `VOP3_Profile` with VOP3P-specific flags such as `IsVOP3P`, DPP support, packed asm formatting, true16 handling, and mixed-precision operand lists.
- `VOP3PInst`, `VOP3PInstDotWithDual`, `VOP3_VOP3PInst`, `VOP3_VOP3PInst_t16` are the main pseudo-instruction generators. They wrap patterns, DPP variants, tied-output constraints, and GFX11+ subtarget conditions.
- Large pattern multiclasses such as `MadFmaMixFP32Pats`, `MadFmaMixFP16Pats`, `MadFmaMixFP16Pats_t16`, `VOP3PSatPat`, `UDot2Pat`, `SDot2Pat`, `WMMAPat`, and `SWMMACPat` drive SelectionDAG matching from generic IR/intrinsics into backend pseudos.
- Matrix instruction profiles are centralized in `VOPProfileMAI`, `VOPProfileSMFMAC`, `VOPProfileWMMA`, and especially `VOP3PWMMA_Profile`, which computes modifier availability, operand register classes, index-key handling, matrix-scale/reuse fields, and pattern operand DAGs from type-level parameters.
- Encoding-side classes such as `VOP3PeWmma`, `VOP3PX2e`, `VOP3P_Real_*`, `VOP3P_DPP16`, and `VOP3P_DPP8_Base` connect pseudos to real opcodes and bit layouts for specific generations and decoder namespaces.
- Generated lookup tables `MAIInstInfoTable`, `WMMAOpcode2AddrMappingTable`, `WMMAOpcode3AddrMappingTable`, and `WMMAInstInfoTable` expose metadata used later by C++ backend code.

Dependencies and integration role:
- Depends heavily on AMDGPU TableGen infrastructure defined elsewhere: `VOPProfile`, `VOP3_Profile`, `VOP3P_Pseudo`, `VOP3_DPP_Pseudo`, `GCNPat`, register operands like `VGPR_32`/`ADst_*`, predicates like `HasFmaMixInsts`, and intrinsic/pattern nodes such as `int_amdgcn_*`, `AMDGPUmul_*`, `fma`, `fminimum`, etc.
- Integrates frontend intrinsics and generic DAG ops into concrete ISA selections, while also defining asm/disasm behavior and encoder/decoder metadata. This file sits on the critical path for instruction selection, register constraints, assembly aliases, and binary encoding for packed/vector/matrix AMDGPU instructions.

Notable configuration and feature gating:
- Many families are guarded by precise predicates: `HasVOP3PInsts`, `HasMadMixInsts`, `HasFmaMixBF16Insts`, `HasDot*Insts`, `HasMAIInsts`, `HasGFX950Insts`, `HasWMMA128bInsts`, `HasSWMMACGfx1200Insts`, `isGFX125xOnly`, `WaveSizePredicate = isWave32/isWave64`, and `True16Predicate`.
- Several instruction names intentionally alias or rename across generations, for example packed min/max naming, `mad_mix` vs `fma_mix`, and MFMA/SMFMAC assembler aliases.
- GFX generation splits are substantial: older VI/GFX10 encodings coexist with GFX11/12/13 VOP3Pe encodings and special decoder namespaces like `GFX1170`, `GFX12W64`, `GFX90A`, `GFX940`, `GFX1250`.

Risks and tricky areas:
- The file encodes many hardware-specific overloads of modifier bits. Comments explicitly note fragile behavior, such as VOP3P source modifier printing, clamp/tied-output issues, special handling for `mixhi`, and inline-constant restrictions for scaled MFMA.
- Pattern explosion is actively managed with special non-associative helper nodes (`NonACAdd`, `NonACAMDGPUmul_*`) and hand-written dot8 patterns; edits here can easily regress compile time or matching behavior.
- Register overlap constraints are subtle for MFMA/WMMA/SWMMAC. Classes use tied operands, `@earlyclobber`, AGPR/VGPR dual forms, and twoaddr-to-threeaddr mapping tables to satisfy hardware hazards. Small profile mistakes would likely cause RA or verifier failures.
- Some profile definitions appear intentionally asymmetric or non-obvious, e.g. BF16 true16 reuse of `VOP_F16_F16_F16_F16`, special `DiffVdstSrc2` WMMA cases, and packed/non-packed op_sel handling. These require cross-checking with hardware semantics before refactoring.

Study notes:
- Read this in layers: first the profile classes, then pseudo generators, then SelectionDAG patterns, then WMMA/MFMA profile families, then real-encoding multiclasses and opcode lists.
- The most reusable abstractions are the profile classes; most later instruction definitions are just declarative instantiations of those profiles.
- For backend debugging, start from an intrinsic or mnemonic, find its `defm`, then trace the profile, pattern multiclass, and finally the `VOP3P_Real_*` encoding entry.
- WMMA/SWMMAC support is the densest part of the file: `VOP3PWMMA_Profile` is effectively the semantic core for GFX12+ matrix instructions.
