# Research: sources/llvm-project/clang/include/clang/AST/Availability.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/Availability.h`
Purpose: data structures for availability syntax and declaration-level availability state. `AvailabilitySpec` models one `@available` clause item, while `AvailabilityInfo` stores platform/domain plus introduced/deprecated/obsoleted/unavailable flags and supports `mergeWith` / `createFromDecl`. Integration role: this is the AST-side storage that later diagnostics and platform gating logic consume. Risks/study notes: `validateAnyAppleOSVersion` hardcodes `>= 26.0` for `anyAppleOS`, and the visible `operator==` compares version/flag fields but not `Domain`, which is either a deliberate normalization choice or a subtle comparison hazard worth checking in implementation code.
