# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/TargetLoweringInfo.h

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/TargetLoweringInfo.h`
- Purpose: declares the target-specific lowering-info abstraction.
- Important symbols/configuration: virtual hooks for `convertSyncScope` and CIR-to-target address-space mapping, plus factory functions for AMDGPU, NVPTX, and SPIR-V.
- Dependencies/integration: consumed by `TargetLoweringPass` and created by `LowerModule`.
- Risks/study notes: default `getTargetAddrSpaceFromCIRAddrSpace` returns `0`, so targets without overrides collapse all CIR address spaces to the default target space.
