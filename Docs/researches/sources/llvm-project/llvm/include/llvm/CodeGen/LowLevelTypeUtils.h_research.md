# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LowLevelTypeUtils.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LowLevelTypeUtils.h`
- Purpose: conversion helpers between LLVM IR `Type`, codegen `LLT`, and legacy `MVT/EVT`, plus floating-point semantic lookup.
- Important API: `getLLTForType`, `getMVTForLLT`, `getApproximateEVTForLLT`, `getLLTForMVT`, `getFltSemanticForLLT`.
- Dependencies/integration: bridges GlobalISel-style low-level types with SelectionDAG-era value types and `DataLayout`.
- Risks/study notes: conversions are explicitly “rough/approximate”; pointer-vs-integer distinctions can be lost when converting to `MVT`, and scalable vector gaps are called out for `LLT`.
