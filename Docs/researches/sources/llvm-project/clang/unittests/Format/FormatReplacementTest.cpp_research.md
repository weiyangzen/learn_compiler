# Research: sources/llvm-project/clang/unittests/Format/FormatReplacementTest.cpp

Source group: `group-006118-a72d6f16d6ec`
Grouped report: `Docs/researches/groups/group-006118-a72d6f16d6ec_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatReplacementTest.cpp`
This file tests post-edit formatting workflows: given a set of source replacements, clang-format should compute additional replacements that reflow code and reorder includes correctly. It targets the tooling integration path rather than plain full-file formatting.

Important symbols and configuration:
- Inherits from `ReplacementTest` in `../Tooling/ReplacementTest.h`, which supplies an in-memory source context and helper conversion to `tooling::Replacements`.
- `FormatCodeAfterReplacements` verifies `formatReplacements(Code, Replaces, Style)` can reflow only the affected areas after semantic edits such as type replacement and `0` to `nullptr` conversion, honoring `Style.ColumnLimit = 20`.
- `SortIncludesAfterReplacement` verifies that inserting a new include triggers include sorting in the final replacement set.
- Final output is checked by applying the returned replacements with `applyAllReplacements`.

Dependencies and integration role:
- Depends on the clang tooling replacement test harness and `clang/Format/Format.h`.
- This is an integration test for editor/fix-it/refactoring workflows where tooling first mutates code, then asks clang-format to repair layout and include order incrementally.

Risks and study notes:
- Coverage is intentionally narrow: one general reflow case and one include-sorting case. It proves the contract exists, not that all replacement interactions are safe.
- These tests matter for ABI/tooling consumers because `formatReplacements` sits on the path used by automated refactorings and diagnostics that emit source edits rather than whole-file rewrites.
- The unchanged badly spaced line in the first test confirms the formatter is expected to limit edits to replacement-affected regions, which is a key incremental-formatting behavior.
