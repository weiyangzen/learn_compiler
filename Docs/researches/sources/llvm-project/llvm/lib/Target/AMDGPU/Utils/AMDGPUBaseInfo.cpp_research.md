# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.cpp

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.cpp`
Purpose: implementation body for AMDGPU target “base info” utilities used by asm parsing/printing, MC/lowering decisions, occupancy/resource calculations, metadata parsing, and instruction/property classification across many GPU generations.

- Core configuration entrypoint is `DefaultAMDHSACodeObjectVersion`, a hidden `cl::opt` that supplies the fallback HSA code object version when module flags or asm directives do not override it.
- A large amount of behavior is ISA-version keyed: waitcnt field packing/unpacking, depctr field widths, implicit arg offsets, VOPD encoding family selection, resource granularity, wave size, LDS size, SGPR/VGPR limits, SMRD offset legality, and feature predicates like `isGFX11Plus`.
- The file is heavily table-driven through generated includes from `AMDGPUGenInstrInfo.inc` and `AMDGPUGenSearchableTables.inc`; wrapper functions such as `getMIMGOpcode`, `getMUBUFOpcode`, `getWMMAIsXDL`, `getVOPDFull`, and divergence-format lookups expose those generated tables as stable helpers.
- `namespace IsaInfo` is the main hardware resource model: it computes wavefront size, CU/WGP interpretation, max waves/workgroups, SGPR/VGPR alloc and encoding granules, addressable register counts, occupancy, and dynamic-VGPR special cases. This is integration-critical for register allocation, occupancy tuning, and kernel descriptor emission.
- `namespace VOPD` encapsulates dual-issue operand layout/validation logic. `ComponentProps`, `ComponentLayout`, `ComponentInfo`, and `InstInfo` model how X/Y component operands map into parsed operands and MC operands, and detect bank conflicts / invalid VGPR pairing. This is subtle and highly correctness-sensitive.
- Metadata and attribute helpers are concentrated in utilities like `getIntegerPairAttribute`, `getIntegerVecAttribute`, `hasValueInRangeLikeMetadata`, `ClusterDimsAttr::get`, and argument-passing predicates such as `isArgPassedInSGPR`; these bridge LLVM IR attributes/metadata into backend policy.
- Assembly/encoding helpers include register-name parsing (`parseAsmPhysRegName`), literal-inline checks (`isInlinableLiteral*`, packed-16 variants, `encode32BitLiteral`), SMRD offset encoding, message encoding/validation (`SendMsg`), export-target parsing (`Exp`), MTBUF format conversions, and `DepCtr` symbolic encoding/decoding.
- Integration role: this is a shared utility hub used by multiple AMDGPU backend layers, so many “small” helpers here are effectively ABI/encoding policy. Changes ripple into assembler syntax acceptance, emitted instruction encodings, metadata blobs, and occupancy/resource computation.
- Risks: many branches encode hardware generation quirks with magic constants; wrong version gating can silently corrupt encodings. Several helpers assume generated tables are complete and consistent. There are many “default/fallback” paths that may mask unsupported combinations until late.
- Study notes: trace by subsystem rather than top-to-bottom. Start with `IsaInfo`, `DepCtr`/waitcnt, VOPD, SMRD offset handling, then instruction-table wrappers. The anonymous-namespace bitfield helpers (`packBits`, `unpackBits`, width/shift selectors) are foundational for the waitcnt/depctr code.
