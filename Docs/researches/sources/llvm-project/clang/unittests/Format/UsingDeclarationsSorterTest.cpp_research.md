# Research: sources/llvm-project/clang/unittests/Format/UsingDeclarationsSorterTest.cpp

Source group: `group-006123-89be4b0babd1`
Grouped report: `Docs/researches/groups/group-006123-89be4b0babd1_research.md`

## `sources/llvm-project/clang/unittests/Format/UsingDeclarationsSorterTest.cpp`
Purpose: unit tests for `format::sortUsingDeclarations`, covering ordering, block segmentation, deduplication, comment preservation, range-limited sorting, and style-dependent comparator behavior.

Important symbols/configuration:
- `UsingDeclarationsSorterTest::sortUsingDeclarations(...)` wraps `format::sortUsingDeclarations`, applies returned `tooling::Replacements`, and asserts replacement application succeeds.
- `DEBUG_TYPE` plus `LLVM_DEBUG` emit before/after buffers for opt-in debugging.
- Tests explicitly switch `FormatStyle::SortUsingDeclarations` between `SUD_LexicographicNumeric` and `SUD_Lexicographic`.

Dependencies:
- `clang/Format/Format.h` for sorter API and style enum.
- `tooling::Range`, `tooling::Replacements`, and `applyAllReplacements` from clang tooling infrastructure.
- `llvm/Support/Debug.h` and `gtest`.

Integration role:
- This suite defines the expected public behavior of using-declaration sorting as a source-to-source transformation.
- It verifies that sorting respects formatting boundaries: empty lines, `using namespace`, PP directives, `clang-format off/on`, comments, aliases, and scopes.
- Range-based tests confirm integration with partial-formatting workflows used by editors and incremental tools.

Risks:
- Assertions are output-string exact, so unrelated whitespace/comment movement changes can break tests.
- Comparator behavior differs subtly between lexicographic modes, especially for namespace-depth ordering and case handling; those policy choices are encoded here.
- Deduplication behavior is tested only for plain using declarations, not aliases or more complex syntax.

Study notes:
- The helper overload that defaults to full-file range mirrors normal formatter usage.
- The tests imply sorting operates on contiguous blocks and preserves block boundaries aggressively.
- Operator using-declarations are intentionally left unsorted semantically (`operator()`, `operator-`, `operator+` case), showing the sorter avoids over-normalizing tricky declarations.
- The namespace-depth cases are useful for understanding the comparator’s “name before namespace subtree” policy.
