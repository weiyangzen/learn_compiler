# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibFunc.cpp

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibFunc.cpp`

- Purpose: implementation of AMDGPU libcall identity handling: parse mangled/unmangled names, reconstruct mangled names, derive function types, validate signatures, and look up or synthesize declarations in a module.
- Important symbols/config: `manglingRules[]` is the core data table and is indexed by `AMDGPULibFunc::EFuncId`; `UnmangledFuncInfo` covers pipe builtins; `ParamIterator`, `ItaniumParamParser`, and `ItaniumMangler` implement decode/encode logic; hidden flag `amdgpu-enable-ocl-mangling-mismatch-workaround` changes address-space mangling behavior.
- Dependencies: `AMDGPULibFunc.h`, `AMDGPU.h`, LLVM string utilities/maps/switches, IR type APIs, command-line support, and attribute/type compatibility helpers.
- Integration role: shared utility layer used by optimization and lowering code to reason about AMD/OpenCL math/builtin library functions as structured entities instead of raw strings.
- Risks: enum/table order coupling is strict and easy to break; unmangled builtin validation is weak because it mostly knows argument count, not full type shape; `getFunction` has a fast-pow module-flag bringup hack; mangling behavior depends on the workaround flag, so ABI expectations can shift.
- Study notes: the file is best understood as three layers: rule tables, parse/mangle machinery, then module interaction (`isCompatibleSignature`, `getFunction`, `getOrInsertFunction`).
