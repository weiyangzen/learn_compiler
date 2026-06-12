# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SuspiciousCallArgumentCheck.cpp

## Purpose
Implements detection of function calls where two arguments appear swapped based on argument names, parameter names, and type compatibility.

## Important APIs/Data Structures
Defines default heuristic configuration for equality, abbreviation, prefix, suffix, substring, Levenshtein, Jaro-Winkler, and Dice similarity. It stores enabled heuristics, per-heuristic bounds, an abbreviation dictionary, and per-call vectors of argument/parameter names and types. Type helpers check reference/qualification, pointer/array, pointee compatibility, and general type convertibility.

## Control Flow
The constructor reads heuristic toggles, thresholds, minimum identifier length, and abbreviations. `registerMatchers` finds call expressions with at least two arguments inside a function declaration. `check` resolves caller and callee, skips recursion and overloaded unary/binary symbol operators, extracts parameter and argument names/types, adjusts the initial argument index for lambdas and `operator()`, compares every argument pair, validates name length and cross-type compatibility, tests whether names look swapped under any enabled heuristic, and emits a call-site warning plus a declaration note.

## Dependencies
Uses AST matchers, function/call declaration APIs, `llvm::StringMap`, string similarity algorithms from LLVM support headers included in the source, option utilities, and clang type compatibility facilities.

## Integration Points
Registered as `readability-suspicious-call-argument`; paired header declares configuration storage and helper methods.

## Risks
This is heuristic by design, so false positives and false negatives depend on thresholds, abbreviations, short-name filtering, and type-compatibility rules. Only argument expressions that spell as variable or function declaration references get useful names; other expressions are skipped by empty names. Template, pointer, array, reference, and qualification compatibility are complex and can affect diagnostics.

## Test/Build Signals
Tests should cover all heuristics, configured bounds, abbreviation parsing failures, minimum-name length, swapped/non-swapped pairs, incompatible types, pointers/arrays/references/qualifiers, lambdas, `operator()`, recursive calls, overloaded operators, and diagnostic notes on callee declarations.
