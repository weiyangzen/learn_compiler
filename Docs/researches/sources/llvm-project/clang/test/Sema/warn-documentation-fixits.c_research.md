# Research: sources/llvm-project/clang/test/Sema/warn-documentation-fixits.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-documentation-fixits.c`
- Purpose: C-mode fix-it coverage for `\deprecated` documentation comments lacking a matching deprecation attribute.
- Important symbols: `test_deprecated_1`..`4`, macros `MY_ATTR_DEPRECATED` and `ATTRIBUTE_DEPRECATED`.
- Dependencies/integration: run under C18 and C2x; fix-it output changes between GNU `__attribute__((deprecated))` and C2x `[[deprecated]]`.
- Risks/study notes: useful for how documentation analysis consults language mode and existing macros before suggesting an attribute spelling.
