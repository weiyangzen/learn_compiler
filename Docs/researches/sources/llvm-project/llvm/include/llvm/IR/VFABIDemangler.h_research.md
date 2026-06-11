# Research: sources/llvm-project/llvm/include/llvm/IR/VFABIDemangler.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/VFABIDemangler.h`
- Purpose: declares parsing and representation utilities for vector-function ABI mangling/demangling.
- Important symbols: enums `VFParamKind` and `VFISAKind`; `VFParameter`, `VFShape`, `VFInfo`; helper constructors `VFShape::getScalarShape` and `VFShape::get`; namespace `VFABI` constants `_LLVM_`, `_LLVM_Scalarize_`, `MappingsAttrName`, plus APIs like `tryDemangleForVFABI`, `createFunctionType`, `getVectorVariantNames`, `setVectorVariantNames`.
- Dependencies/integration: depends on IR type/function classes, `ElementCount`, `Align`, and `CallInst`; used where LLVM maps scalar functions to vector variants and reads/writes the `"vector-function-abi-variant"` attribute.
- Risks/study notes: scalable-vector VF recovery depends on `FunctionType`, not just the mangled name; `VFShape` validation is deferred to `hasValidParameterList`; `VFInfo::isMasked` assumes at most one global predicate and that it is last.
