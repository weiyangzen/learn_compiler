# Research: sources/llvm-project/clang/unittests/Format/SortImportsTestJS.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/SortImportsTestJS.cpp`
- Purpose: validates JavaScript/TypeScript import/export sorting, regrouping, symbol sorting, merging, and formatting interactions.
- Important symbols/config: `SortImportsTestJS : testing::Test`; `sort(...)` pipeline calls `sortIncludes(...)`, `applyAllReplacements(...)`, then `reformat(...)`; default style is `getGoogleStyle(LK_JavaScript)`.
- Coverage highlights: basic sorting, default and named bindings, wrapped multi-line imports, comment preservation, grouping by path kind (absolute/parent/relative), exports, side-effect imports, affected-range behavior, trailing commas, case-insensitive ordering, default-import parsing regressions, merge behavior, `clang-format off`, TypeScript `import =` aliases, `import/export type`, and reserved identifier `template`.
- Dependencies: `FormatTestUtils.h`, `clang/Format/Format.h`, `llvm/Support/Debug.h`, `gtest`.
- Integration role: uses the generic include-sorting API for JS sources, showing clang-format treats JS/TS import management as part of the same replacement/reformat pipeline used for C/C++ includes.
- Risks: comments note at least one known merge/comment-loss issue; merging rules intentionally avoid side-effect/default/star cases, so behavior is conservative and fragmented by syntax form.
- Study notes: the most useful mental model is “sort includes” generalized to JS module declarations, with additional symbol-level normalization inside `{...}` and TS-specific syntax awareness.
