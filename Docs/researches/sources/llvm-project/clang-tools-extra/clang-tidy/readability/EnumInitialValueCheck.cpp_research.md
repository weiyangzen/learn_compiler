# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/EnumInitialValueCheck.cpp

## Purpose
Implements `readability-enum-initial-value`, which enforces consistent enum enumerator initialization. Accepted styles are no explicit values, only the first value explicit, or every enumerator explicit; optional checks also remove redundant explicit zero or sequential values.

## Important APIs/Data Structures
Helper predicates classify enum declarations: none initialized, first-only initialized, all initialized, zero-initialized first enumerator, and explicit sequential values. Custom AST matchers bind inconsistent enums as `inconsistent`, explicit-zero-first enums as `zero_first`, and sequential enums as `sequential`. `cleanInitialValue` removes an `=` token and initializer expression when safe.

## Control Flow
The constructor reads `AllowExplicitZeroFirstInitialValue` and `AllowExplicitSequentialInitialValues`. `registerMatchers` always registers the inconsistent-style matcher and conditionally registers redundancy matchers when the options disallow those forms. `check` emits the primary inconsistent-enum diagnostic and notes each missing initializer, inserting computed `APSInt` values as fix-its. For redundancy cases it diagnoses and removes initializer text when source ranges are valid and not macro-backed.

## Dependencies
Uses AST declarations, AST matchers, Clang diagnostics, source locations, `Lexer`, local `utils::lexer::findNextTokenSkippingComments`, and LLVM algorithms and `SmallString`.

## Integration Points
The implementation corresponds to `EnumInitialValueCheck.h` and uses clang-tidy option storage. It is integrated into the readability module as a source-spelled traversal check.

## Risks
Sequential detection deliberately ignores likely bitmask enums by rejecting all-power-of-two sequences, but enum semantics can still be domain-specific. Fix-its depend on token scanning around enumerator locations and skip macro ranges. The inconsistent fix-it inserts explicit values based on evaluated enum values, which may be surprising for intentionally implicit aliases.

## Test/Build Signals
Tests should cover unnamed enums, macro enums, negative values, non-literal constant expressions, bitmask-like enums, zero-first removal, sequential removal, and fix-it ranges around comments.
