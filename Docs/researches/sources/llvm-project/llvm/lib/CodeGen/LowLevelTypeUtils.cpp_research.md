# Research: sources/llvm-project/llvm/lib/CodeGen/LowLevelTypeUtils.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LowLevelTypeUtils.cpp`
- Purpose: conversion helpers between LLVM IR `Type`, GlobalISel `LLT`, SelectionDAG `MVT`, approximate `EVT`, and floating-point semantics.
- Important symbols/configuration: `getLLTForType`, `getMVTForLLT`, `getApproximateEVTForLLT`, `getLLTForMVT`, `getFltSemanticForLLT`. Behavior depends on `LLT::getUseExtended()`.
- Dependencies: `DataLayout`, `VectorType`, `PointerType`, `APFloat`, `MVT/EVT`, and LLVM type IDs.
- Integration role: bridges type systems used by IR lowering and codegen backends, especially GlobalISel/SelectionDAG interop.
- Risks: `getApproximateEVTForLLT` intentionally maps non-vector LLTs to integer EVTs only, so it is approximate by design. `getLLTForType` returns empty `LLT()` for unsupported/unsized cases.
- Study notes: the file is mostly policy decisions for representation choice, not complex control flow. The float-specific branches matter if `LLT` extended typing is enabled.
