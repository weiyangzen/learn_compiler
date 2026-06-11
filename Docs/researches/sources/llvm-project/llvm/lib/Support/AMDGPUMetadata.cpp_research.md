# Research: sources/llvm-project/llvm/lib/Support/AMDGPUMetadata.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/Support/AMDGPUMetadata.cpp`
- Purpose: declares YAML serialization/deserialization for AMDGPU HSAMD metadata structures.
- Important symbols: YAML traits for `AccessQualifier`, `AddressSpaceQualifier`, `ValueKind`, `ValueType`, mapping traits for `Kernel::*::Metadata` and top-level `HSAMD::Metadata`, plus `HSAMD::fromString` / `toString`.
- Dependencies: `llvm/Support/YAMLTraits.h`, AMDGPU metadata schema types, and standard `std::optional`.
- Integration role: schema boundary between in-memory AMDGPU kernel metadata and YAML textual form used by tooling/serialization.
- Risks: many fields are defaulted on parse, so absent vs explicit zero/false is often collapsed; serialization omits empty attrs/args/code/debug collections when outputting; removed `ValueType` is accepted for backward-compatible parsing but deliberately not emitted.
- Study notes: required fields are enforced for key ABI-like kernel properties such as argument size/alignment and code-prop segment sizes/wavefront size.
