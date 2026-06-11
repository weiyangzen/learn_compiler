# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/HLSLRootSignature.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/HLSLRootSignature.cpp`
- Pretty-printing support for HLSL/DXIL root-signature data structures.
- Implements `operator<<` overloads for registers, visibility, sampler/filter/address/comparison enums, resource classes, flag bitsets, and composite root-signature elements such as `RootConstants`, `DescriptorTable`, `DescriptorTableClause`, `RootDescriptor`, and `StaticSampler`.
- Central helper `printFlags` iterates bitmasks via `countr_zero`, formats known flags through `enumToStringRef`, and emits `invalid: <bit>` for unknown bits. `dumpRootElements` prints an interleaved list of variant `RootElement`s.
- Uses a local `OverloadedVisit` wrapper so `std::visit` over `RootElement` variants remains exhaustively checked when variants change.
- Risks/study notes: this file is diagnostic/debug focused, not validation logic. String output stability matters if tests or tooling depend on exact formatting.
