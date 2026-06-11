# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFAbstractMemberAccess.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAbstractMemberAccess.cpp`
Purpose: transforms `llvm.preserve.*access.index` and related BPF CO-RE intrinsics into relocatable global loads/GEPs, preserving kernel-structure access semantics across kernels.
Important symbols/configuration: `BPFCoreSharedInfo::insertPassThrough`, `CallInfo`, `AIChain`/`BaseAICalls`, anon-record typedef tracking, `IsPreserveDIAccessIndexCall`, chain validation, `computeBaseAndAccessKey`, `computeAccessKey`, `GetFieldInfo`, `transformGEPChain`, `removePreserveAccessIndexIntrinsic`.
Dependencies: `BPFCORE.h`, `BPFTargetMachine`, DWARF/BTF debug metadata, LLVM intrinsics, debug info types.
Integration role: core CO-RE lowering pass, converting rich debug-typed access chains into relocatable artifacts later consumed by BPF loaders.
Risks: metadata-driven and full of fatal-error paths for malformed or unsupported patterns, especially bitfields, arrays, anonymous typedef cases, and enum/type info requests; global key naming encodes relocation semantics and must stay stable.
Study notes: this is one of the most important BPF target files; the access-key construction and `btf_ama` globals are the critical concepts.
