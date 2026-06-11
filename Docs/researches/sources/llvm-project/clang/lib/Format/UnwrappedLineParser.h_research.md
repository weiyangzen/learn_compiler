# Research: sources/llvm-project/clang/lib/Format/UnwrappedLineParser.h

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Format/UnwrappedLineParser.h`
Purpose: declares the formatter phase that turns a token stream into `UnwrappedLine` runs, the structural unit consumed by later formatting passes.

Important symbols/configuration:
- `struct UnwrappedLine` carries tokens, indent/PP levels, macro/pragma flags, declaration hints, continuation state, and opening/closing block line indexes.
- `class UnwrappedLineConsumer` is the callback boundary; `consumeUnwrappedLine()` emits lines and `finishRun()` marks one coherent parse run.
- `class UnwrappedLineParser` exposes `parse()` and a large private parsing surface for C++, ObjC, JS, C#, Verilog, macros, and preprocessor branches.
- Macro and PP state are explicit: `ExpandedLines`, `Unexpanded`, `InExpansion`, `Reconstruct`, `PPStack`, `PPBranchLevel`, include-guard tracking.

Dependencies:
- Relies on `FormatToken`, `FormatStyle`, `AdditionalKeywords`, `SourceManager`, `IdentifierTable`, `MacroExpander`, LLVM containers, and parser-local token typing from `Macros.h`.

Integration role:
- This is the central syntax-to-layout bridge for clang-format. It normalizes many language constructs into isolated unwrapped lines so later formatting can change intra-line layout without cross-line structural damage.

Risks:
- State surface is large and highly coupled: macro reconstruction, multi-run PP parsing, include-guard indentation fixups, and language-specific parsers can interact subtly.
- Comment in header admits known risk around `Line.Level` underflow/mis-accounting.

Study notes:
- Trace `parseLevel`, `parseStructuralElement`, `addUnwrappedLine`, and conditional-compilation helpers first.
- The “multiple coherent runs” model is important for understanding formatting with `#if` and macro expansion.
