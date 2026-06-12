# Research: sources/llvm-project/libcxx/include/__functional/unary_negate.h

## Purpose
This header implements the removed/deprecated `std::unary_negate` and `std::not1` adapters for unary predicates.

## Important APIs/Data Structures
`unary_negate<Predicate>` stores a predicate and derives from `__unary_function<Predicate::argument_type, bool>`. `not1` constructs the adapter.

## Control Flow
The call operator accepts the predicate's `argument_type` and returns `!__pred_(__x)`.

## Dependencies
It depends on `__config` and `__functional/unary_function.h`.

## Integration Points
This is a legacy `<functional>` adapter available through C++17 or later under `_LIBCPP_ENABLE_CXX20_REMOVED_NEGATORS`.

## Risks
It requires predicates with legacy typedefs and must maintain deprecated availability exactly. Modern replacements such as `not_fn` have different forwarding behavior, so this adapter should remain intentionally narrow.

## Test/Build Signals
Tests should cover `not1`, predicate typedef requirements, deprecation diagnostics, constexpr since C++14 behavior, and compatibility macro availability in C++20+.
