# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/LowerModule.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/LowerModule.cpp`
- Purpose: implements `LowerModule`, the lightweight target/ABI context object used by CIR lowering passes.
- Important symbols/configuration: `createCXXABI` chooses Itanium-family lowering for many ABI kinds and rejects Microsoft; `createTargetLoweringInfo` selects AMDGPU/NVPTX/SPIR-V mappings by triple arch; `createLowerModule` reconstructs a target from module triple and optional `OptInfoAttr`.
- Dependencies/integration: target lowering and ABI lowering passes call `createLowerModule(mod)` to obtain target info, ABI implementation, and optimization settings derived from CIR module attrs.
- Risks: language/codegen options are mostly defaulted with `MissingFeatures` assertions, so many frontend settings are currently not preserved into lowering; absence of a module triple causes pass skipping.
- Study notes: this file explains why target lowering is module-attribute-driven rather than frontend-context-driven at this stage.
