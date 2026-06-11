# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBanks.td

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBanks.td`
- Purpose: TableGen source defining the AMDGPU register banks consumed by generated register-bank metadata.
- Important symbols/configuration:
  - `SGPRRegBank`: scalar registers across sizes from 16-bit through 1024-bit.
  - `VGPRRegBank`: vector registers across analogous sizes.
  - `VCCRegBank`: pseudo-bank for condition masks, using `SReg_32`/`SReg_64`.
  - `AGPRRegBank`: accumulator register bank for MFMA/MAI-style instructions.
- Dependencies:
  - Depends on named AMDGPU register classes like `SReg_32`, `VGPR_32`, `AReg_64`, etc., defined elsewhere in target descriptions.
- Integration role:
  - Feeds `AMDGPUGenRegisterBank.inc`, which the C++ implementation includes for bank IDs and generated declarations.
  - The explicit `VCCRegBank` definition is foundational for the boolean-policy described in `AMDGPURegisterBankInfo.cpp`.
- Risks:
  - Manual class lists must stay aligned with register-class evolution; missing a class here would silently skew GlobalISel bank reasoning.
  - `VCC` is a semantic pseudo-bank, not a normal physical bank, so downstream code must preserve its special interpretation.
- Study notes:
  - This file is short but conceptually important: the entire C++ layer assumes exactly these four bank categories and their size coverage.
