# Research: sources/llvm-project/clang/unittests/Format/FormatTestTextProto.cpp

Source group: `group-006121-100ad9043a59`
Grouped report: `Docs/researches/groups/group-006121-100ad9043a59_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestTextProto.cpp`
- Purpose: verifies formatting of TextProto input via `FormatTestBase`, including protobuf text messages, angle-bracket submessages, repeated fields, extensions, comments, and string literal behavior.
- Important symbols: fixture overrides `getDefaultStyle()` to `getTextProtoStyleWithColumns(60)`, so all `verifyFormat` calls inherit a TextProto-oriented style unless explicitly overridden.
- Configuration under test: `AlwaysBreakBeforeMultilineStrings`, `Cpp11BracedListStyle`, and alternate styles like `getGoogleStyle(FormatStyle::LK_TextProto)` appear alongside the default text-proto style.
- Dependencies: `FormatTestBase.h` supplies `verifyFormat`, `verifyNoChange`, and style helpers; `gtest` is pulled transitively through the base.
- Integration role: acts as the main visible spec for TextProto formatting semantics: top-level bin-packing avoidance, message-vs-scalar key spacing, extension syntax `[a.b/c]`, comment normalization, repeated list initializers, and line-breaking rules around nested submessages.
- Risks and study notes: many cases depend on proto-specific grammar disambiguation between `{}`, `<>`, `[]`, strings, comments, and extension keys. Several tests intentionally preserve over-column extension names because alternative breaks are considered worse, which indicates heuristic rather than strict column enforcement.
