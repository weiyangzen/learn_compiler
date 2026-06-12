# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MagicNumbersCheck.cpp

## Purpose
Implements `readability-magic-numbers`, which reports integer and floating-point literals embedded in code unless they are configured exceptions or appear in contexts treated as constants.

## Important APIs/Data Structures
Helper functions recursively inspect `DynTypedNode` parents to identify constant initialization, type aliases, and bit-field widths. The constructor parses semicolon-style option lists into sorted ignored integer, float, and double vectors. `DefaultIgnoredIntegerValues` and `DefaultIgnoredFloatingPointValues` provide built-in exception lists.

## Control Flow
`registerMatchers` always binds integer literals and conditionally binds floating literals. `check` uses `TraversalKindScope(TK_AsIs)` and calls the templated `checkBoundMatch` from the header. The implementation predicates skip constants, aliases, template substitution artifacts, string user-defined literals, synthetic integer locations, bit-field widths, ignored literal values, and macro-body expansions.

## Dependencies
Uses AST matchers, `ASTContext` parent traversal, Clang type APIs, `Lexer`, local `utils/OptionsUtils.h`, LLVM algorithms, `APFloat`, and `APInt`.

## Integration Points
Backs `MagicNumbersCheck.h`. The template in the header calls implementation helpers to make integer and floating literal processing share a single diagnostic path.

## Risks
Integer handling uses `getZExtValue`, so extremely large literals or signed interpretation need careful testing. Floating comparisons use converted `float`/`double` values and sorted binary search. Parent-recursive constant detection can be sensitive to AST shape and template substitution.

## Test/Build Signals
Tests should cover ignored defaults/options, powers of two, zero, floating semantics, constants, enum constants, type aliases, bit-fields, user-defined literals, synthetic/template literals, and macro-body expansions.
