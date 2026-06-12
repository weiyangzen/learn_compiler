# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MacroUsageCheck.cpp

## Purpose
Implements preprocessor-based diagnostics for macros that should be replaced with constexpr constants/functions/templates or that violate all-caps naming policy.

## Important APIs/data structures
Defines `isCapsOnly`, `MacroUsageCallbacks`, option storage for `AllowedRegexp`, `CheckCapsOnly`, and `IgnoreCommandLineMacros`, plus `warnMacro()` and `warnNaming()`.

## Control flow
The PP callback ignores builtin/header-guard/empty/token-pasting/stringizing macros and optionally command-line macros. In normal mode it warns when a macro name fails the allowed regex and the body looks like a constant, function-like macro, or variadic macro. In caps-only mode it diagnoses non-uppercase names.

## Dependencies
Uses `PPCallbacks`, `MacroDirective`, `MacroInfo`, tokens, source manager, LLVM regex and algorithms, and clang-tidy diagnostics.

## Integration points
Registered as `cppcoreguidelines-macro-usage` in the listed module.

## Risks
Macro body classification is heuristic, skips token-pasting/stringizing macros, and regex behavior controls large parts of diagnostic volume.

## Test/build signals
Tests should cover object-like constants, function-like and variadic macros, allowed regex, caps-only mode, command-line macros, header guards, empty macros, `__attribute` leading tokens, and token-pasting exclusions.
