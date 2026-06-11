# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/Targets/AMDGPU.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/Targets/AMDGPU.cpp`
- Purpose: AMDGPU specialization of `TargetLoweringInfo`.
- Important symbols/configuration: `AMDGPUAddrSpaceMap` maps CIR language address spaces to LLVM AMDGPU address spaces (`FLAT`, `PRIVATE`, `LOCAL`, `GLOBAL`, `CONSTANT`); subclass overrides `getTargetAddrSpaceFromCIRAddrSpace`.
- Dependencies/integration: selected in `LowerModule` when the triple arch is `amdgcn`; feeds `TargetLoweringPass` type/attr rewriting.
- Risks/study notes: correctness hinges on `cir::LangAddressSpace` enum ordering matching the table indices.
