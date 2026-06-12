# Research: sources/llvm-project/libcxx/include/__expected/expected.h

## Purpose
This C++23 header implements `std::expected<T, E>` and its `void` specialization: a discriminated value-or-error type with observers, assignment, swapping, and monadic operations.

## Important APIs/Data Structures
Key internals are `__expected_base<T,E>`, `__expected_void_base<E>`, tagged construction helpers, `__conditional_no_unique_address`, and padding-fit detection. Public APIs include constructors from values, `unexpected`, `in_place`, and `unexpect`; assignment; `emplace`; `swap`; `operator*`, `operator->`, `value`, `error`, `value_or`, `error_or`; monadic `and_then`, `or_else`, `transform`, `transform_error`; and equality operators.

## Control Flow
The implementation stores either value or error in a named union plus a `has_value` flag. Layout helpers decide whether the flag can live in tail padding while respecting lifetime replacement rules. Assignments and swaps branch on both operands' states, using `__make_exception_guard` and nothrow-move constraints to preserve strong exception guarantees. `value()` throws `bad_expected_access` or aborts in no-exceptions mode.

## Dependencies
It depends on expected support headers, assertions, invoke, construct/destroy helpers, many type traits, `as_const`, exception guards, forwarding/move/swap, verbose abort, and initializer lists.

## Integration Points
It consumes `unexpected`, `unexpect_t`, and `bad_expected_access`; it is the core implementation surfaced by public `<expected>`.

## Risks
Object lifetime, `[[no_unique_address]]`, padding reuse, trivial special members, and exception guarantees are tightly coupled. Constraint bugs can change overload resolution or allow ill-formed instantiations.

## Test/Build Signals
Coverage should include C++23 gating, invalid `T`/`E` static assertions, triviality/relocatability, value/error transitions, throwing constructors during assignment/swap, monadic overload value categories, `void` specialization, no-exceptions aborts, and C++26 constrained equality paths.
