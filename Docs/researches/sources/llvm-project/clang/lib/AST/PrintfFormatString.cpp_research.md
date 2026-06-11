# Research: sources/llvm-project/clang/lib/AST/PrintfFormatString.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/PrintfFormatString.cpp`
- Purpose: parses `printf`-style format strings, classifies specifiers, and computes/repairs expected argument types for diagnostics.
- Important symbols: `ParsePrintfSpecifier`, `ParsePrintfString`, `ParseFormatStringHasSArg`, `parseFormatStringHasFormattingSpecifiers`, and `PrintfSpecifier::{getScalarArgType,getArgType,fixType,toString}`.
- Parsing behavior: the parser handles positional arguments, flags, width, precision, vector modifiers, length modifiers, Objective-C modifiers, and final conversion specifiers; it also recognizes OSLog privacy blocks (`%{private}`, `mask.*`, etc.) via regex-driven parsing.
- Platform/language dependencies: behavior is gated by `LangOptions` and `TargetInfo` for OpenCL, Darwin, MSVCRT, FreeBSD-kernel extensions, and fixed-point support; several conversion letters change meaning depending on platform.
- Integration role: this is core infrastructure for semantic format checking in Clang diagnostics and analyzers; `FormatStringHandler` callbacks receive parsed specifiers and error conditions.
- Type reasoning: `getScalarArgType` maps conversion/length combinations onto `ASTContext` types, including `%n` pointer forms, wide-char/wide-string cases, vectorized floating formats, and fixed-point extensions; `fixType` rewrites specifiers toward a matching type when producing fix-its.
- Risks/study notes: the file mixes standard C rules with many vendor extensions, so correctness is branch-heavy; some cases intentionally return `Invalid` or decline fixes for complex/opaque builtin types; `%n` is deliberately excluded from fix-up logic.
