# Research: sources/llvm-project/clang/test/Layout/ms-x86-aligned-tail-padding.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-aligned-tail-padding.cpp`
Purpose: tests MS layout use or non-use of aligned tail padding across normal bases, virtual bases, vftables/vbtables, and strongly aligned members on x86 and x64. Key symbols are base families `B0`..`B6X`, aligned marker types like `A16`/`A16X`, and derived aggregates `A`..`I`, `AX`..`DX`; checks pin exact `nvsize` and virtual-base placement. Integration role: this protects the ABI logic deciding whether tail padding may host later fields or control pointers; study note is that several structs intentionally show large gaps where alignment outranks apparent free space.
