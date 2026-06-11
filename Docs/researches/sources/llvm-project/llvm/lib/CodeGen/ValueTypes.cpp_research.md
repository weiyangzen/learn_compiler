# Research: sources/llvm-project/llvm/lib/CodeGen/ValueTypes.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ValueTypes.cpp`
- Purpose: provides core `EVT`/`MVT` implementation for extended/simple codegen value types, including LLVM-type conversion, stringification, vector helpers, and floating-point semantics lookup.
- Key symbols: `EVT::getExtended*`, `EVT::getTypeForEVT`, `EVT::getEVTString`, `MVT::getVT`, `EVT::getEVT`, `MVT::getFltSemantics`.
- Important mechanics: extended types are backed by `LLVMTy`; vector helpers preserve `ElementCount` and scalable/fixed distinctions; `getEVTString` handles generic vectors plus special targets like RISC-V vector tuples, AArch64 `svcount`, AMDGPU buffer pointer pseudos, CHERI capabilities, wasm refs, etc.
- Dependencies/integration: bridges LLVM IR `Type` / `VectorType` / `TargetExtType` with codegen value-type enums used throughout SelectionDAG and lowering code.
- Risks/study notes: some APIs intentionally warn or abort on unsupported assumptions, e.g. `getExtendedVectorNumElements()` warns for scalable vectors and returns min count; `MVT::getVT` / `EVT::getEVT` require callers to handle pointers separately via `DataLayout`; this file is foundational ABI/tooling glue, so target-specific enum additions must stay synchronized with `GenVT.inc` and type-ID handling.
