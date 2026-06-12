# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FormatStringConverter.cpp

## Purpose
`FormatStringConverter.cpp` implements conversion from printf-style format strings to C++ `std::format`/`std::print` format strings, including related argument rewrites needed to preserve printf behavior.

## Important APIs/data structures
- `FormatStringConverter` subclasses `analyze_format_string::FormatStringHandler` and receives callbacks from `ParsePrintfString`.
- `ArgumentFix` records casts or wrappers to insert around arguments.
- `ArgCStrRemovals` tracks matcher results where `std::string::c_str()` or `data()` can be removed.
- `ArgRotates` records argument reordering when printf width or precision arguments precede the formatted value.
- Helpers map signed and unsigned integer types, detect real `char`, and reject unreplaceable macros in the format string.

## Control flow
Construction validates the string literal, rejects most macro-spelled pieces except supported `inttypes.h` PRI macros, parses the cooked printf string, and appends rewritten literal text. Each specifier is converted by `HandlePrintfSpecifier()`, which copies preceding text, rejects unsupported `%n` and `%m`, translates the format spec, and records argument edits. `finalizeFormatText()` may convert a trailing newline into `println` style if configured. `applyFixes()` emits the string-literal replacement, performs argument rotations, adds casts, and removes redundant string `c_str()` calls.

## Dependencies
The implementation depends on Clang format-string analysis, AST matchers, source manager and preprocessor macro APIs, `LexerUtils`, `FixItHintUtils`, `tooling::fixit`, and LLVM string utilities. It also relies on target information and language options for correct printf parsing.

## Integration points
Checks that migrate printf-like APIs instantiate this converter, inspect `canApply()` and `conversionNotPossibleReason()`, then call `applyFixes()` on their diagnostic. The converter can request use of a newline-printing function through `usePrintNewlineFunction()`.

## Risks
The conversion is deliberately partial: unsupported specifiers, out-of-range positional arguments, unknown integer type mappings, and unreplaceable macros abort conversion. Strict signedness compatibility can introduce casts and depends on recognizing variadic printf-style calls. Argument rotations and overlapping `c_str()` removals require precise source ranges, making macro and unusual formatting layouts risky.

## Test/build signals
Build coverage comes from clang-tidy utils and Clang format-string libraries. Tests should include printf literals, positional arguments, dynamic width and precision, enum and bool formatting, pointer casts, PRI macros, unsupported `%n`/`%m`, trailing newline handling, and `std::string::c_str()` removal.
