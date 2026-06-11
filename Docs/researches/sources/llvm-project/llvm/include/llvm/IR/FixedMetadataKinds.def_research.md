# Research: sources/llvm-project/llvm/include/llvm/IR/FixedMetadataKinds.def

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/FixedMetadataKinds.def`
Purpose: X-macro source of fixed metadata kind IDs and their canonical string names.

Important symbols/configuration: requires client definition of `LLVM_FIXED_MD_KIND(EnumID, Name, Value)` and expands it for reserved IDs like `dbg`, `tbaa`, `prof`, `llvm.loop`, `callback`, `memprof`, `kcfi_type`, `alloc_token`, `nofpclass`, `inline_history`, and others.

Dependencies/integration: consumed by code generating enums/tables in LLVMContext/metadata infrastructure. Numeric IDs here are ABI-like within LLVM internals because many fast paths use fixed IDs instead of dynamic lookup.

Risks: numeric stability matters. Reordering or reassigning values would break code assuming these fixed IDs.

Study notes: this file is declarative, but it reveals which metadata kinds LLVM treats as built-in rather than user-extensible/dynamic.
