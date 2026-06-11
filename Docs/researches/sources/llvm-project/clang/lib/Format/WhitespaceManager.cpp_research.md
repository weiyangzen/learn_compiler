# Research: sources/llvm-project/clang/lib/Format/WhitespaceManager.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Format/WhitespaceManager.cpp`
Purpose: implements whitespace replacement synthesis and post-layout alignment logic for clang-format.

Important symbols/configuration:
- `WhitespaceManager::Change` is the core unit: original range, target spacing/newlines, alignment anchors, token-length metadata, PP continuation state, and conditional nesting.
- `generateReplacements()` runs the full pipeline: sort changes, compute line-break metadata, apply alignment passes, then materialize `tooling::Replacements`.
- Generic alignment engine is `AlignTokens(...)` plus `AlignTokenSequence(...)`; specialized callers handle macros, assignments, declarations, bitfields, short `case` labels, TableGen constructs, ternaries, trailing comments, escaped newlines, and array initializers.
- `appendIndentText()` encodes tab policy variants (`UT_Never`, `UT_Always`, `UT_ForIndentation`, etc.) when generating final whitespace text.

Dependencies:
- Uses `FormatToken`/`TokenAnnotator` metadata heavily, `SourceManager` for source ordering and slicing, `tooling::Replacements`, and many `FormatStyle` switches.

Integration role:
- This is the final layout materializer for formatted token streams. Upstream formatter phases decide breaks/spacing; this component turns them into stable, source-ordered edits with extra alignment passes.

Risks:
- Alignment is intentionally stateful and heuristic-heavy; recursive scope handling, comment reflow interaction, PP runs, and in-token changes are all subtle.
- Several comments mark known hacky or fragile behavior, especially trailing comment handling and array-initializer splitting.
- Source-order de-duplication in `generateChanges()` must avoid overlapping replacements.

Study notes:
- Start with `generateReplacements()`, then `calculateLineBreakInformation()`, then one alignment family at a time.
- `AlignTokens` is the reusable algorithm to understand before studying specialized alignment options.
