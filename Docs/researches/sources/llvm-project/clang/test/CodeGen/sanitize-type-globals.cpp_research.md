# Research: sources/llvm-project/clang/test/CodeGen/sanitize-type-globals.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-type-globals.cpp`
Purpose: focuses on TypeSanitizer global metadata/type-descriptor emission for complete types, incomplete externs, and class globals. Important symbols are `CompleteS`, globals `x`, `xExtern`, `y`, `d`, `_ZN1b1eE`, and helper functions `g`/`h`; checks inspect generated `__tysan_v1_*` descriptors, `llvm.used`, ctor registration, and `!llvm.tysan.globals` metadata. Dependencies are `-fsanitize=type` and C++ type lowering; integration role is binary metadata generation for global type tracking. Risk/study notes: incomplete types intentionally lack rich descriptors, so this file is about what can and cannot be described at compile time.
