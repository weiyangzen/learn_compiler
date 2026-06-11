# Research: sources/llvm-project/llvm/include/llvm/Frontend/HLSL/RootSignatureMetadata.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/RootSignatureMetadata.h`
- Purpose: convert between HLSL root-signature `RootElement` structures and LLVM metadata / MC DXBC root-signature descriptors.
- Error type: `RootSignatureValidationError` is a dedicated `ErrorInfo` with string message only.
- Builder side: `MetadataBuilder` takes `LLVMContext` plus `ArrayRef<RootElement>` and emits an `MDNode*` root via `BuildRootSignature`, delegating to type-specific `Build*` helpers.
- Parser side: `MetadataParser` consumes `MDNode* Root` and produces `Expected<mcdxbc::RootSignatureDesc>` for a requested version; it has specialized parse helpers for each element kind plus `validateRootSignature`.
- Important enum: `RootSignatureElementKind` encodes metadata tags for flags/constants/SRV/UAV/CBV/descriptor tables/static samplers.
- Dependencies: IR metadata/constants, `DXContainerRootSignature`, HLSL root-signature structures, LLVM `Error`.
- Integration role: this is the bridge between IR-level metadata persistence and downstream DXBC/DXIL root-signature consumption.
- Risks/study notes: validation is separate from parsing, so malformed-but-parseable metadata remains a concern path; version-sensitive semantics are caller-controlled through `ParseRootSignature(uint32_t Version)`.
