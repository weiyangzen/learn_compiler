# Research: sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLRootSignature.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLRootSignature.h`
- Purpose: in-memory representation of HLSL root-signature elements plus text serialization hooks.
- Core data structures: `Register`, `RootConstants`, `RootDescriptor`, `DescriptorTable`, `DescriptorTableClause`, `StaticSampler`, and `RootElement` (`std::variant` over all element kinds plus `dxbc::RootFlags`).
- Important constants/config: `NumDescriptorsUnbounded`, `DescriptorTableOffsetAppend`; default-initialized sampler/filter/addressing values; version-sensitive `setDefaultFlags` in `RootDescriptor` and `DescriptorTableClause`.
- Dependencies: DXContainer/DXIL ABI enums, `raw_ostream`, `variant`, numeric limits.
- Integration role: gives frontend/runtime code a structured representation close to the HLSL root-signature DSL while remaining serializable.
- Risks/study notes: `DescriptorTable` is modeled indirectly by saying the preceding `NumClauses` elements are its clauses, so element ordering is semantically significant; samplers are invalid in `RootDescriptor`, guarded by `llvm_unreachable`.
