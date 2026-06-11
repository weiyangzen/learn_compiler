# Research: sources/llvm-project/llvm/lib/BinaryFormat/AMDGPUMetadataVerifier.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/AMDGPUMetadataVerifier.cpp`
- Purpose: schema verifier for AMDGPU HSA metadata V3 stored as MsgPack documents.
- Important symbols: `MetadataVerifier::verifyScalar`, `verifyInteger`, `verifyArray`, `verifyEntry`, `verifyScalarEntry`, `verifyIntegerEntry`, plus domain-specific `verifyKernelArgs`, `verifyKernel`, and top-level `verify`.
- Dependencies: `msgpack::DocNode`/`MapDocNode`, `StringSwitch`, `function_ref`; validator logic is string-enum based and relies on in-place `DocNode::fromString` coercion when `Strict` is false.
- Integration role: validates metadata structure and enumerated values before downstream AMDGPU consumers trust the document.
- Risks: non-strict mode mutates nodes during verification by coercing strings into typed scalars; accepted keys are hardcoded, so schema drift requires code edits; verification only checks shape/value membership, not cross-field semantic consistency.
- Study notes: the accepted `.value_kind`, `.address_space`, access-mode, language, and required kernel fields are effectively the visible V3 schema.
