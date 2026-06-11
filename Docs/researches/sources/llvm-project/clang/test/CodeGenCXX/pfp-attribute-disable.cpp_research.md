# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-attribute-disable.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-attribute-disable.cpp`
Purpose: verifies `no_field_protection` opt-out on individual pointer fields under experimental pointer-field-protection (PFP). Important symbols: non-standard-layout `S`, `ptr1`, `ptr2`, and load/store helper functions. Dependencies/integration: AArch64 Linux with experimental PFP ABI/tagging; checks key off `llvm.protected.field.ptr`. Risks/study notes: confirms per-field disabling works even when the surrounding type would otherwise be instrumented.
