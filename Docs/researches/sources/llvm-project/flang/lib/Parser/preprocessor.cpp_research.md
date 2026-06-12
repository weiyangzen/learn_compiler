# Research: sources/llvm-project/flang/lib/Parser/preprocessor.cpp

## Purpose

`preprocessor.cpp` implements Flang's preprocessing support for macro definitions and expansion, predefined macros, conditional compilation directives, include processing, line directives, and integer expression evaluation for `#if` and `#elif`. It is used by the prescanner while converting source into cooked characters.

## Important APIs and Data Structures

- `Definition` represents object-like, function-like, variadic, disabled, and predefined macros. Key methods are constructors, `set_isDisabled()`, `Print()`, `Tokenize()`, `GetArgumentIndex()`, and `Apply()`.
- `Preprocessor` owns macro definitions, saved macro-name storage, an `AllSources` reference, conditional state, and predefined macro counters. Key methods are `DefineStandardMacros()`, `TokenizeMacroBody()`, `Define()`, `Undefine()`, `MacroReplacement()`, `ReplaceMacros()`, `Directive()`, `PrintMacros()`, `IsNameDefined()`, `IsNameDefinedEmpty()`, `IsFunctionLikeDefinition()`, `SkipDisabledConditionalCode()`, `IsIfPredicateTrue()`, and `LineDirective()`.
- Token helpers include `Stringify()`, `TokenPasting()`, `AnyTokenPasting()`, `IsTokenPasting()`, `IsDefinedKeyword()`, `TokenizeMacroNameAndArgs()`, and `ExpressionValue()`.
- External data structures include `TokenSequence`, `CharBlock`, `Prescanner`, `AllSources`, `SourceFile`, `ProvenanceRange`, and parser `Message`.

## Control Flow

Macro definition tokenization rewrites formal argument names to internal `~A`, `~B`, and similar placeholders so `Definition::Apply()` can substitute actual arguments later. Macro application handles stringification with `#`, token pasting with `##`, variadic `__VA_ARGS__`, `__VA_OPT__`, argument macro replacement when allowed, and recursive rescanning while temporarily disabling the macro currently being expanded.

`MacroReplacement()` scans token sequences for identifiers that are defined macros or `defined` in `#if` expressions. Object-like predefined macros such as `__FILE__`, `__LINE__`, `__TIMESTAMP__`, and `__COUNTER__` are expanded from current source provenance. Function-like macros parse arguments across nested parentheses and support partial replacement when a macro invocation is split across available tokens.

`Directive()` dispatches preprocessor directives after validating the leading `#`. It handles `#define`, `#undef`, conditional directives, `#error`, `#warning`, `#comment`, `#note`, `#include`, `#line`, and numeric/string line directives. Disabled conditional regions are skipped by scanning directive nesting until a matching active `#else`, true `#elif`, or `#endif` is found.

`IsIfPredicateTrue()` expands macros in expression mode, removes blanks, and evaluates the result with `ExpressionValue()`, which implements mixed Fortran/C integer operators, relations, logical operators, shifts, exponentiation, and ternary selection.

## Dependencies

This file depends on `flang/Parser/preprocessor.h`, `prescan.h`, Flang character and message utilities, `llvm/Support/FileSystem.h`, and LLVM raw streams. It depends on `AllSources` for compiler insertions, macro-call provenance, file paths, line numbers, include file opening, and line directive updates. It depends on `Prescanner` for directive tokenization, include recursion, diagnostics, and current provenance.

## Integration Points

`parsing.cpp` configures and invokes the preprocessor through `Prescanner`, while `Prescanner` calls `Directive()` and `ReplaceMacros()` as it processes source lines. Macro provenance is integrated with `AllSources` so diagnostics and expanded text can trace back to macro definitions and call sites. Include handling creates nested `Prescanner` instances for included files. Macro dumps are exposed through `Parsing::EmitPreprocessorMacros()`.

## Risks

Macro expansion is sensitive to token boundaries, blanks, provenance, and partial function-like macro calls; regressions can silently change cooked source. Token pasting performs limited sanity checks and can still interact unexpectedly with Fortran and C operator spellings. Conditional expression evaluation uses signed 64-bit arithmetic and reports overflow/divide-by-zero diagnostics, so changes may affect preprocessing decisions. Include handling must preserve correct search roots for quoted includes and avoid losing diagnostics on missing or malformed paths. `std::localtime()` is used for date/time macros and timestamp formatting, which is process-global state.

## Test and Build Signals

Build signals include successful compilation with the preprocessor header and prescanner APIs. Behavioral signals include object-like and function-like macro expansion, recursive macro disabling, stringification, token pasting, variadic macros and `__VA_OPT__`, predefined macro provenance, macro dump ordering, conditional skipping with nested `#if`/`#else`/`#elif`/`#endif`, expression evaluation diagnostics, include-file search and nested prescan behavior, and correct `#line` source-position remapping.
