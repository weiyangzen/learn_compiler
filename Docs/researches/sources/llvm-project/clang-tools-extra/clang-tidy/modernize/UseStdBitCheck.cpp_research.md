# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdBitCheck.cpp

## Purpose
Implements detection of common bit idioms replaceable by C++20 `<bit>` functions: `std::has_single_bit`, `std::popcount`, `std::rotl`, and `std::rotr`.

## Important APIs/Data Structures
Important structures are the `IncludeInserter`, `HonorIntPromotion` option, matcher lambdas for binary operations, and bound nodes such as `has_single_bit_expr`, `popcount_expr`, `rotate_expr`, and shift amount literals.

## Control Flow
Matchers detect unsigned variable idioms, `std::bitset<N>(v).count()`, and paired shifts ORed together. `check` branches by bound expression, validates sizes and macros, chooses the replacement function, and inserts `<bit>`.

## Dependencies
Depends on clang AST matchers, `utils::IncludeInserter`, and `llvm::formatv` for generated replacement text.

## Integration Points
Integrated through preprocessor callbacks for include insertion and option storage. It is gated to C++20 in the header because the replacement APIs are C++20 standard library facilities.

## Risks
Risks include integer promotion subtleties, overflowing shifts, bitset sizes smaller than the source type, and missing rotations when the pattern differs from exact literal-shift forms.

## Test/Build Signals
Build signal is use of modern clang AST APIs and `<bit>` include insertion support. Tests should cover unsigned constraints, macro ranges, promotion option behavior, `rotl` vs `rotr`, and no-fix diagnostics for unsafe patterns.
