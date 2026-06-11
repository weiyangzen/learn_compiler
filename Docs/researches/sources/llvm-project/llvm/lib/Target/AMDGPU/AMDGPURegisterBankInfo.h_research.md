# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBankInfo.h

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBankInfo.h`
- Purpose: declaration surface for the AMDGPU register-bank selector/repair logic used by GlobalISel.
- Important symbols:
  - `AMDGPURegisterBankInfo final : AMDGPUGenRegisterBankInfo`: concrete target implementation.
  - Public state `Subtarget`, `TRI`, `TII`: the class is tightly parameterized by subtarget and instruction/register info.
  - Key APIs mirror the `.cpp`: `applyMappingImpl`, `getInstrMapping`, `getInstrAlternativeMappings`, `isScalarLoadLegal`, waterfall helpers, readfirstlane helpers, and specialized mapping helpers for loads/images/BFE/MAD/SMULU64.
  - `OpRegBankEntry` and `addMappingFromTable`: template support for compact alternative-mapping tables.
- Dependencies/configuration:
  - Pulls in LLVM codegen IR types (`RegisterBankInfo`, `MachineBasicBlock`, `Register`) plus generated declarations from `AMDGPUGenRegisterBank.inc`.
- Integration role:
  - Acts as the contract between generic GlobalISel infrastructure and AMDGPU-specific legality/repair code.
  - Exposes both selection-time queries and mutation-time helpers, showing this component is expected to both classify and transform MIR.
- Risks:
  - The interface is large and mostly specialized; changing signatures or semantics will ripple through many opcode-specific paths.
  - Several helpers expose implementation strategy directly, which makes refactoring harder.
- Study notes:
  - Use this header as a map of responsibilities before reading the `.cpp`; the method groups roughly separate mapping selection, legalization helpers, and special-case lowerings.
