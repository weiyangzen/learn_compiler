# Research: sources/llvm-project/clang/include/clang/AST/FormatString.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/FormatString.h`
- Purpose: public API for parsing and semantically analyzing `printf`/`scanf`-family format strings, including Objective-C and platform extensions.
- Important symbols: shared parser model lives in `analyze_format_string` (`OptionalFlag`, `LengthModifier`, `ConversionSpecifier`, `ArgType`, `OptionalAmount`, `FormatSpecifier`, `FormatStringHandler`); specialized fronts are `analyze_printf::PrintfSpecifier` and `analyze_scanf::ScanfSpecifier`.
- Dependencies/configuration: depends on `CanonicalType`, `ASTContext`, `TargetInfo`, `LangOptions`, and raw string slices (`const char *`, `StringRef`) rather than AST nodes. Numerous extension points are encoded in enums: Apple, GNU, MSVCRT, FreeBSD, C23, fixed-point, Objective-C, `os_log`-related privacy/mask modifiers.
- Integration role: underpins compile-time diagnostics for malformed format strings, type mismatches, positional arguments, width/precision argument validation, and special APIs like `os_log`.
- Risks: parsing is intentionally low-level and pointer-based; many invariants rely on positions inside the original buffer staying valid. The compatibility model is nuanced: `ArgType::MatchKind` distinguishes benign promotions, pedantic mismatches, signedness issues, and likely-confusion cases, so consumers must not collapse it to simple boolean success/failure.
- Study notes: the split between syntax (`Parse*`) and semantic argument typing (`getArgType`, `matchesType`, `fixType`) is the main mental model. `FormatStringHandler` is the callback seam used by different diagnostics layers.
