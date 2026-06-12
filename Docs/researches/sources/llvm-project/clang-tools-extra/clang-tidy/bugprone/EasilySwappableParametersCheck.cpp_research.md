# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/EasilySwappableParametersCheck.cpp

Purpose
- Implements `bugprone-easily-swappable-parameters`, detecting adjacent function parameters of similar or mutually convertible types that are easy to pass in the wrong order.

Important APIs/data structures
- Large internal model namespace defines `MixFlags`, `ConversionSequence`, `MixData`, `Mix`, `MixableParameterRange`, standard/user-defined conversion approximation, and range modeling. Filter logic handles ignored names/type suffixes, similar name prefix/suffix suppression, and usage-related suppression through visitors/matchers.

Control flow
- Constructor parses options; `registerMatchers()` targets function definitions and explicit specializations with at least `MinimumLength` parameters, excluding overloaded unary/binary operators; `check()` scans parameter ranges, applies filters and mixability modeling, emits range diagnostics plus notes about endpoints, aliases, binding power, implicit conversions, and conversion functions.

Dependencies
- Depends heavily on ASTContext, RecursiveASTVisitor, ASTMatchers, Lexer source text extraction, LLVM debug support, SmallSet, and tidy option utilities.

Integration points
- Registered as `bugprone-easily-swappable-parameters`; options are public class members declared in the header and serialized by `storeOptions()`.

Risks
- The conversion model is approximate by design and complex; false positives/negatives can occur around overloaded conversions, ambiguous conversions, qualifiers, function pointers, templates, macros, and source-text type suffix extraction. Similar-use suppression can hide real API design issues.

Test/build signals
- Tests should cover every option, ignored names/suffixes, typedef/common type notes, qualifiers, const references, pointers, numeric/enum/derived conversions, user-defined constructors/operators, templates/specializations, overloaded operators, same-use suppression heuristics, name-similarity suppression, and diagnostic note de-duplication.
