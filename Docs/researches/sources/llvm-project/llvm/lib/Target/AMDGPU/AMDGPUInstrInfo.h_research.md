# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.h

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.h`
- Purpose: declares shared AMDGPU instruction-info lookup APIs and image/intrinsic metadata structs used across IR and machine passes.
- Important symbols:
  - `isUniformMMO` and `getIntrinsicID`.
  - `RsrcIntrinsic` and `lookupRsrcIntrinsic` for resource-operand metadata.
  - `D16ImageDimIntrinsic` and `lookupD16ImageDimIntrinsic`.
  - `ImageDimIntrinsicInfo`, which is the key schema for image intrinsic operand layout: counts, operand indexes, and overload-type argument positions (`BiasTyArg`, `GradientTyArg`, `CoordTyArg`).
  - `getImageDimIntrinsicInfo` and `getImageDimIntrinsicByBaseOpcode`.
- Dependencies/configuration:
  - Includes `Utils/AMDGPUBaseInfo.h` for `MIMGDim` and related base target enums/types.
  - Forward declares `MachineMemOperand` and `MachineInstr`.
- Integration role: central contract between generated intrinsic tables and optimization/lowering code. Files like `AMDGPUImageIntrinsicOptimizer.cpp` and `AMDGPUInstCombineIntrinsic.cpp` depend on these indices instead of hardcoding operand positions.
- Risks:
  - This header encodes many positional fields; any intrinsic signature drift must be kept synchronized with the table producers and all consumers.
  - Small integer field types (`uint8_t`) assume operand counts/indexes stay within range.
- Study notes:
  - `ImageDimIntrinsicInfo` is the most important artifact here; understanding its `VAddrStart`/`VAddrEnd` and specialized indices is essential for reading AMDGPU image optimizations.
