# Research: sources/llvm-project/llvm/lib/ABI/TargetInfo.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/TargetInfo.cpp`
This file provides default `TargetInfo` helpers used by target-specific ABI classifiers. `isAggregateTypeForABI` treats integers/floats/pointers/vectors as scalars and everything else as aggregate, `isPromotableInteger` hardcodes `< 32 bits`, `getNaturalAlignIndirect` builds indirect passing info from type alignment, and `getRecordArgABI` falls back to indirect for records that cannot pass in registers. Dependencies are purely ABI-layer headers; integration role is a reusable default policy base for per-target overrides like BPF. Risks/study notes: several comments explicitly mark current behavior as incomplete, especially the hardcoded 32-bit promotion threshold and missing Microsoft/C++ ABI handling.
