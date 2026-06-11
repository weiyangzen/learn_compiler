# Research: sources/llvm-project/clang/test/Index/nullability.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/nullability.c`
Purpose: verify that libclang exposes nullability qualifiers as attributed types rather than collapsing everything to plain pointers. The file defines one plain pointer and four nullability-annotated pointer globals.

Important symbols/configuration: `_Nonnull`, `_Nullable`, `_Null_unspecified`, `_Nullable_result`, plus `CINDEXTEST_INCLUDE_ATTRIBUTED_TYPES=1` to force attributed-type printing. Dependencies are Clang nullability syntax support, `c-index-test -test-print-type`, and `FileCheck`. Risk is mostly API-surface drift: if attributed-type printing or nullability spellings change, checks fail immediately.

Study notes: the checks distinguish `typekind=Attributed`, `nullability=...`, `canonicaltype=int *`, and `modifiedtype=int *`, so this file is specifically guarding libclang type-introspection fidelity.
