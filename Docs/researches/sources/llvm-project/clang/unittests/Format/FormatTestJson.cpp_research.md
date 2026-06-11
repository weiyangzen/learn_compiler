# Research: sources/llvm-project/clang/unittests/Format/FormatTestJson.cpp

Source group: `group-006120-8904c27df671`
Grouped report: `Docs/researches/groups/group-006120-8904c27df671_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestJson.cpp`
- Purpose: JSON formatter tests, including array/object layout, colon spacing, disabled formatting, and special handling for JSON’s non-JavaScript top-level grammar.
- Important symbols/configuration: `FormatTestJson` provides a custom `format(...)` that prepends `x = ` when `Style.isJson()` and formatting is enabled, explicitly “tricking” JSON into JavaScript before calling `reformat`. Helpers include `getStyleWithColumns(...)`, `verifyFormatStable(...)`, and `verifyFormat(...)`.
- Dependencies: `FormatTestUtils.h`, `clang/Format/Format.h`, LLVM debug, and GoogleTest. It also uses `tooling::Replacement` directly to build the temporary prefix transformation before formatting.
- Integration role: validates the JSON language mode shim rather than a distinct parser. Tests cover object/array indentation, optional one-line arrays via `BreakArrays = false`, `SpacesInContainerLiterals = false`, long-string behavior, `DisableFormat`, and `SpaceBeforeJsonColon`.
- Risks: the visible implementation is intentionally synthetic; adding `x = ` means correctness depends on JSON remaining formatter-compatible with JavaScript expression parsing. The comments and typos around “varibale” show this is a pragmatic bridge, not a dedicated JSON formatter pipeline. `StartsWithWhitespaces` exposes an acknowledged over-indentation `FIXME`.
- Study notes: the most important design detail is the top-level prefix hack in `format(...)`; the rest of the file mainly documents expected `FormatStyle` interactions for JSON mode.
