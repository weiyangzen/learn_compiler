# Research: sources/llvm-project/libcxx/test/support/boolean_testable.h

## Purpose
Defines C++20-only helper types whose comparison and predicate results satisfy boolean-testable semantics without simply returning `bool`. These types stress algorithms, iterator concepts, and comparisons that must accept contextual boolean results.

## Important APIs/data structures
`BooleanTestable` wraps a boolean value, converts to `bool`, supports `==`, `!=`, and rvalue `operator!`, but is non-copyable and non-movable. Global constants `yes` and `no` provide stable references. `StrictComparable<T>` returns `BooleanTestable const&` from all relational operators. `StrictUnaryPredicate` and `StrictBinaryPredicate` are generic lambdas returning those references. `StrictBooleanIterator<It>` wraps a random/forward iterator while returning `BooleanTestable const&` from iterator comparisons.

## Control flow
All behavior is gated by `TEST_STD_VER > 17`. Wrapped comparisons choose `yes` or `no` based on the underlying value or iterator. Iterator operations forward arithmetic and dereference to the wrapped iterator.

## Dependencies
Uses `test_macros.h`, `<iterator>`, and `<utility>`. C++20 concepts are implied by the static assertions for `std::forward_iterator` and `std::sentinel_for`.

## Integration points
Used by ranges and algorithms tests to verify that constraints require boolean-testable expressions rather than strict `bool` returns.

## Risks
The non-copyable `BooleanTestable` makes accidental by-value returns fail, so tests must return references or temporaries intentionally. The iterator wrapper relies on the wrapped iterator supporting the operations being exposed.

## Test/build signals
Compilation under pre-C++20 skips the file body. C++20 builds should pass the static iterator concept checks and fail quickly if comparison concepts are over-constrained to `bool`.
