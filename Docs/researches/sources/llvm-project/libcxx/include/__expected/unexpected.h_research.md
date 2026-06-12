# Research: sources/llvm-project/libcxx/include/__expected/unexpected.h

## Purpose
This C++23 header implements `std::unexpected<E>`, the explicit carrier for an `expected` error value.

## Important APIs/Data Structures
It defines validation traits `__is_std_unexpected` and `__valid_std_unexpected`, then class `unexpected<E>` storing `_Err __unex_`. Public APIs include copy/move constructors, direct error construction, `in_place` constructors with optional initializer list, assignment, ref-qualified `error()` accessors, `swap`, equality comparison, and deduction guide `unexpected(E)`.

## Control Flow
Static assertions reject non-object, array, cv-qualified, and nested `unexpected` error types. Constructors forward into the stored error subject to constraints. `swap` delegates to `std::swap` and is conditionally `noexcept`; equality compares the stored error to another `unexpected`'s `error()`.

## Dependencies
It depends on config, type traits for validation/constructibility/swappability, forwarding/move/swap utilities, `in_place_t`, and `initializer_list`.

## Integration Points
`expected.h` accepts `unexpected<E>` for constructing and assigning error states, and reuses the validation trait for valid `E` constraints.

## Risks
Constraint correctness is important to avoid ambiguous construction with `unexpected` or `in_place_t`. Error types must satisfy object and swappability requirements for selected operations.

## Test/Build Signals
Tests should cover invalid error instantiations, CTAD, constructor explicitness, initializer-list construction, all `error()` value categories, swap constraints, and equality across different error types.
