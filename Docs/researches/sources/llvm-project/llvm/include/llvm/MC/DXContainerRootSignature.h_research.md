# Research: sources/llvm-project/llvm/include/llvm/MC/DXContainerRootSignature.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/DXContainerRootSignature.h`
Purpose: in-memory builder/serializer for DXContainer root signatures. Important symbols: data structs for constants/descriptors/ranges/samplers, `RootParametersContainer` with parallel storage plus `ParametersInfo`, and `RootSignatureDesc` with `write`, `getSize`, and offset calculators. Dependencies: DXContainer enums/structs, `SmallVector`, `raw_ostream`. Integration role: lets MC or shader tooling compose root parameter streams while preserving the original parameter ordering across heterogeneous parameter types. Risks/study notes: `Location` indexes into type-specific vectors, so consistency between `ParametersInfo` and backing arrays is critical; version-dependent fields like sampler `Flags` are only documented in comments.
