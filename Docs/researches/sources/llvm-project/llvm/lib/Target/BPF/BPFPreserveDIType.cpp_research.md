# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFPreserveDIType.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFPreserveDIType.cpp`
Implements an IR pass that preserves debug-info types used by `__builtin_btf_type_id()`-style intrinsics. It scans for calls whose callee name starts with `llvm.bpf.btf.type.id`, requires `MD_preserve_access_index`, strips const/volatile wrappers from the `DIType`, creates a synthetic global `llvm.btf_type_id.N$Reloc`, tags it with `BPFCoreSharedInfo::TypeIdAttr`, then replaces the intrinsic with a load plus `insertPassThrough`. Dependencies are BTF relocation constants, debug metadata, and BPF CORE shared helpers. Risks are strict metadata requirements and static `Count` naming state, but the intent is clear: carry type identity through normal codegen as a relocatable global load.
