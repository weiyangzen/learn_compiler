# Research: sources/llvm-project/clang/lib/Format/DefinitionBlockSeparator.cpp

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/DefinitionBlockSeparator.cpp`
- Purpose: implements a `TokenAnalyzer` pass that inserts or removes blank lines around definition blocks such as functions, classes, structs, unions, enums, namespaces, and some JavaScript functions.
- Main flow: `analyze()` checks `Style.SeparateDefinitionBlocks`, computes affected lines, and calls `separateBlocks()`. The pass uses a local `WhitespaceManager` to queue spacing replacements and then merges generated replacements into the final `tooling::Replacements`.
- Important logic: `LikelyDefinition()` identifies declaration/definition starts using line metadata plus token scans; `HasEnumOnLine()` handles enum cases without reliable scope-opening info; `MayPrecedeDefinition()` treats comments, standalone identifiers/macros, C# attributes, and generic constraints as belonging to a following definition block; `FollowingOtherOpening()` avoids inserting redundant blank lines after other openings or PP conditionals.
- Dependencies: `DefinitionBlockSeparator.h`, `TokenAnalyzer` infrastructure, `AnnotatedLine`, `FormatTokenLexer`, `FormatStyle`, `WhitespaceManager`, `tooling::Replacements`, and token classification helpers like `isClangFormatOn`.
- Integration role: this is a style-enforcement pass orthogonal to token wrapping/indentation. It runs on annotated lines and uses formatter metadata rather than parsing AST-level declarations.
- Risks: definition detection is heuristic, not semantic. Macros, comments, enums with split braces, PP conditionals, and C# attributes receive special handling, indicating known ambiguity. Incorrect classification can add/remove blank lines around non-definitions.
