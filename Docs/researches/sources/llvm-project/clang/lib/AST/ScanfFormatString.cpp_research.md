# Research: sources/llvm-project/clang/lib/AST/ScanfFormatString.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/ScanfFormatString.cpp`
- Purpose: parser and type-check helper for `scanf`-family format strings.
- Important symbols:
  - `ParseScanList`: parses `%[...]` scan lists and reports incomplete lists.
  - `ParseScanfSpecifier`: parses one full scanf specifier, including positional args, `*`, width, length modifier, conversion kind, and target-specific extensions.
  - `ScanfSpecifier::getArgType`: maps a parsed specifier to the expected argument pointer type.
  - `ScanfSpecifier::fixType`: mutates a specifier to better match a concrete argument type, including array-width inference for strings.
  - `ParseScanfString`: top-level loop over a format string.
- Configuration and dependencies:
  - Depends on shared format parsing helpers from `FormatStringParsing.h`, AST-side `FormatString.h`, and `TargetInfo`.
  - Visible target/language conditionals: Darwin-only specifiers `D/O/U`, MSVCRT behavior for `%h[cCsS]`, and C99/C++11 named length modifiers.
- Integration role:
  - Feeds Clang’s format-string diagnostics by producing parsed `ScanfSpecifier` objects and expected argument types for semantic checking.
- Risks:
  - Extension handling is target-sensitive; new libc/target behavior must be wired here explicitly.
  - `fixType` only covers builtin/pointer-like cases visible here; complex user types fall back quickly.
  - Invalid specifier recovery deliberately assumes an argument may be consumed, so downstream diagnostics depend on this parser’s recovery choices.
- Study notes:
  - The main flow is `ParseScanfString` → `ParseScanfSpecifier` → `HandleScanfSpecifier`.
  - `getArgType` is the key table for understanding how length modifiers affect expected pointer types.
