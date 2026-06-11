# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/RootSignatureMetadata.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/RootSignatureMetadata.cpp`
- Implements two-way conversion between in-memory HLSL root-signature structures and LLVM metadata, plus metadata-driven validation/error reporting.
- Builder side (`MetadataBuilder`) emits `MDNode` encodings for each `RootElement` variant: `RootFlags`, `RootConstants`, root descriptors, descriptor tables/clauses, and static samplers. Descriptor-table building depends on previously generated clause nodes and pops them back out of `GeneratedMetadata`.
- Parser side (`MetadataParser`) reconstructs `mcdxbc::RootSignatureDesc` from metadata nodes using helpers `extractMdIntValue`, `extractMdFloatValue`, `extractMdStringValue`, and templated `extractEnumValue`, then routes by string tag through `RootSignatureElementKind`.
- Validation layer checks semantic correctness after parse: root-signature version/flags, descriptor register-space and count validity, descriptor-table sampler mixing and register-overflow rules, and static-sampler field validity. Errors are accumulated with `joinErrors` into `RootSignatureValidationError`.
- Dependencies are broad: LLVM metadata/IR APIs, DXIL ABI enums/types, root-signature validation helpers, and `mcdxbc` structures. This file is the metadata ABI bridge between IR and DXIL-style root signature objects.
- Risks/study notes: metadata is string-tagged and positional, so schema drift is high-risk; descriptor-table clause ownership/order is implicit; validation intentionally defers multiple errors, which is good for diagnostics but makes control flow more complex.
