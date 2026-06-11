# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-sizeless-types.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-sizeless-types.c`
Purpose: target-specific rejection test for `counted_by_or_null` with ARM SVE sizeless types. Important symbols are `__SVInt8_t* member` and a plain `__SVInt8_t` field. Integration role: ensures the attribute machinery rejects pointees or fields with no compile-time size even when syntax otherwise fits. Study note: both normal and late-parsed modes are covered, but the semantic outcome should be identical.
