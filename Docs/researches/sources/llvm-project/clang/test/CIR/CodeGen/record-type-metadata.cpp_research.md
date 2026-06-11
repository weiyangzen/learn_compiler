# Research: sources/llvm-project/clang/test/CIR/CodeGen/record-type-metadata.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/record-type-metadata.cpp`
Purpose: ensures CIR record types stay structurally pure while ABI metadata moves into module-level `cir.record_layouts`. Important symbols are `Trivial`, `Empty`, `Aligned`, `NonTrivialDtor`, the `!cir.record` type definitions, and layout attributes like `arg_passing_kind`, `has_trivial_dtor`, and `record_align`. Integration role: this is a metadata-shape contract for later ABI-sensitive passes. Risks/study notes: mixing ABI keywords back into type definitions would make CIR types less reusable and harder to canonicalize.
