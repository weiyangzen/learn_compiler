# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.td

Source group: `group-006462-732e48893ad3`
Grouped report: `Docs/researches/groups/group-006462-732e48893ad3_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.td`

TableGen source defining AMDGPU SI/GCN register objects, subregister indices, register tuples, register classes, alignment-mode variants, and operand wrappers. This file is the declarative source that generates the register metadata consumed by `SIRegisterInfo.cpp/.h` and the rest of the backend.

Important symbols and structure:
- Subregister model:
  - primitive indices `lo16`, `hi16`, `sub0`…`sub31`
  - composed 16-bit indices like `subN_lo16` / `subN_hi16`
  - generated wider covering subregs for tuples of size `{2...6,8,16}`
- Register primitives:
  - `SIReg`, `SIRegLoHi16`, `ApertureRegister`, `FlatReg`
  - encode AMDGPU-specific `HWEncoding` bits for register index, VGPR/AGPR identity, and hi16 marking
- Special/pseudo registers:
  - `VCC`, `EXEC`, `SCC`, `M0`, `FLAT_SCR`, `PRIVATE_RSRC_REG`, `FP_REG`, `SP_REG`, `PC_REG`
  - pseudo/source-only operands like `SRC_VCCZ`, `SRC_EXECZ`, `SRC_SCC`, aperture regs, `LDS_DIRECT`, `ASYNCcnt`, `TENSORcnt`, trap regs, `XNACK_MASK`
- Physical register banks:
  - scalar: `SGPR0..105`
  - vector: `VGPR0..1023`
  - accumulator: `AGPR0..255`
  - trap temporaries: `TTMP*`
- Register classes and tuples:
  - SGPR families (`SGPR_32`, `SGPR_64`, … `SGPR_1024`, plus `SReg_*` supersets and restricted variants excluding `M0`/`EXEC`)
  - VGPR families (`VGPR_16`, `VGPR_32`, tuples `VReg_*`, aligned and low-256 variants)
  - AGPR families (`AGPR_32`, tuples `AReg_*`)
  - mixed classes:
    - `VS_*` for SGPR+VGPR source domains
    - `AV_*` for VGPR+AGPR superclasses
    - alignment-target wrappers via `RegClassByHwMode`
- TSFlags contract in `SIRegisterClass`:
  - bits encode tuple alignment units and whether a class has VGPR/AGPR/SGPR members
  - this is what `SIRegisterInfo` predicates consume (`SIRCFlags`)
- Operand wrappers:
  - `SSrc_*`, `VSrc_*`, `VRegSrc_*`, `VGPROp_*`, `AVSrc_*`, `AVDst_*`, `AVLdSt_*`, `AISrc_*`
  - they encode decoder/encoder methods and register-or-immediate constraints, including true16/fake16 and aligned-load/store cases

Dependencies and integration:
- Generated output feeds `AMDGPUGenRegisterInfo.inc`, register class IDs, decoder methods, named register sets, and subregister metadata.
- `RegClassByHwMode` is used to make the same logical class resolve differently across wave32/wave64 and aligned-VGPR/AV load-store modes; the runtime code in `SIRegisterInfo.cpp` relies on these mode-dependent classes.
- Decoder method strings (`DecodeVReg_*`, `decodeAVLdSt`, `decodeSrcRegOrImm9`, etc.) tie register metadata to MC/instruction decoding.

Risks and sharp edges:
- TSFlags layout must stay synchronized with `SIRCFlags`; breaking that silently corrupts runtime class predicates.
- Alignment-mode cross products are intentionally complex; wrong `RegClassByHwMode` selection would surface as verifier failures, illegal copies, or misaligned spills.
- Artificial hi16, pseudo regs, and source-only registers share names/encodings patterns that are easy to misuse if a caller assumes all classes are allocatable or addressable.
- Allocation priority encodings are nontrivial and deliberately biased by tuple size and AV-vs-A/V constraints; changing them affects regalloc behavior broadly.

Study notes:
- Read this as the declarative schema behind the `.cpp` logic.
- Start with subregs, then physical registers, then class families (`SGPR`, `VGPR`, `AGPR`, `VS`, `AV`), then the hw-mode alignment wrappers.
- The operand definitions matter because many runtime legality checks in `SIRegisterInfo.cpp` are really enforcing constraints declared here.
