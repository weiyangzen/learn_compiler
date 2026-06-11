# Research: sources/llvm-project/clang/lib/Format/UsingDeclarationsSorter.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Format/UsingDeclarationsSorter.cpp`
Purpose: implements a `TokenAnalyzer` pass that sorts and deduplicates consecutive `using` declarations.

Important symbols/configuration:
- `compareLabelsLexicographicNumeric()` and `compareLabelsLexicographic()` define two ordering modes keyed by `FormatStyle::SortUsingDeclarationsOptions`.
- `computeUsingDeclarationLabel()` extracts a sortable label only for true using-declarations like `using A::B;`, not aliases like `using A = B;`.
- `endUsingDeclarationBlock()` sorts one contiguous block, deduplicates identical labels, and emits `tooling::Replacement`s or deletions.
- `UsingDeclarationsSorter::analyze()` identifies sortable blocks, respecting PP directives, blank-line boundaries, comments before `using`, and `Finalized` tokens.

Dependencies:
- Uses `AnnotatedLine`, `FormatToken`, `TokenAnalyzer`, `tooling::Replacements`, `SourceManager`, LLVM sort/unique helpers, and formatter style options.

Integration role:
- This is an optional refactoring-style formatter pass layered over tokenized/annotated lines, producing textual replacements rather than directly mutating tokens.

Risks:
- Replacement text is sliced from raw source spans; incorrect token extents or comments mixed into a declaration could produce awkward rewrites.
- Deduplication deletes source ranges entirely, so boundary correctness matters.
- Only affected blocks are rewritten; partial formatting behavior depends on `AffectedRangeMgr`.

Study notes:
- The block-finalization routine is the main logic center.
- Distinguish how sorting keys differ between “lexicographic” and “lexicographic numeric” modes.
