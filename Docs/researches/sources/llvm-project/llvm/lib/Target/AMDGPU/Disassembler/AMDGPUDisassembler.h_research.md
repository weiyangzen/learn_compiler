# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.h

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.h`
- Purpose: Public declaration of the AMDGPU disassembler and symbolizer classes used by the MC layer.
- Important symbols:
  - `AMDGPUDisassembler` owns `MCInstrInfo`, references `MCRegisterInfo`/`MCAsmInfo`, tracks decode state (`Bytes`, `Literal`, `HasLiteral`, `EnableWavefrontSize32`, `CodeObjectVersion`), and exposes the decode/fixup helpers implemented in the `.cpp`.
  - `tryDecodeInst` templates abstract table-driven decoding for 32/64/96/128-bit instruction words.
  - Kernel-descriptor entry points are explicit: `onSymbolStart`, `decodeKernelDescriptor`, `decodeKernelDescriptorDirective`, and `decodeCOMPUTE_PGM_RSRC{1,2,3}`.
  - `AMDGPUSymbolizer` overrides branch-symbol insertion and records referenced addresses.
- Dependencies and integration role:
  - Depends on LLVM MC disassembler interfaces plus AMDGPU `SIDefines.h`.
  - This header is the contract between generated table decoders, the AMDGPU target registration code, and the concrete implementation in `AMDGPUDisassembler.cpp`.
- Risks and study notes:
  - Many helpers are public only because table-generated decoder code needs access; this widens the surface area and makes naming consistency important.
  - The class exposes numerous subtarget predicates (`isGFX*`, `hasArchitectedFlatScratch`, `isBufferInstruction`) that encode policy assumptions used throughout decoding; behavioral changes often require coordinated updates in both declaration and implementation.
