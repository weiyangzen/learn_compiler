# Research: sources/llvm-project/clang/test/CodeGenCXX/homogeneous-aggregates.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/homogeneous-aggregates.cpp`
- Purpose: large ABI classification suite for homogeneous aggregates/HFAs/HVAs across PPC, ARM32/64, Windows x64, and Windows ARM64.
- Important symbols/config: families `D1`..`D5`, `HVAWithEmptyBase`, `HVAWithEmptyBitField`, extensive `pr47611`, `protected_member`, `polymorphic`, `non_trivial_*`, `pr62223`; `CC` macro switches to `vectorcall` on x86_64.
- Dependencies/integration: target-specific calling conventions and ABI rules; checks parameter/return lowering shape (`sret`, inreg aggregates, coerced vector/array forms).
- Risks/study notes: extremely ABI-sensitive and intentionally cross-target; valuable for studying when bases, empty subobjects, triviality, access control, or user-provided special members change aggregate classification.
