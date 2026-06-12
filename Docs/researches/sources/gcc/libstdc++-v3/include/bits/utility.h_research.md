# Research: sources/gcc/libstdc++-v3/include/bits/utility.h

## Purpose
This file is the internal subset of `<utility>` that libstdc++ needs broadly without pulling in the full public header. It provides tuple protocol helpers, integer-sequence machinery, in-place tags, `ignore`, pack element utilities, and newer C++26 constant-wrapper support.

## Important APIs/Data Structures
Early in the file, `tuple_size`/`tuple_element` cv-qualified forwarding specializations normalize tuple-like protocol behavior and expose `tuple_size_v`, `tuple_element_t`, and the internal `__tuple_element_t`.

`__find_uniq_type_in_pack()` is a small compile-time search utility that returns the unique index of a type in a parameter pack or `sizeof...(_Types)` if it is absent or duplicated.

The largest new subsystem is `constant_wrapper`, enabled under `__glibcxx_constant_wrapper`. Its supporting pieces are:

- `_CwFixedValue`, including array specializations that capture NTTP-friendly fixed values,
- `_ConstExprParam`, identifying wrapper-like operands,
- `_CwOperators`, which defines a wide set of arithmetic, logical, relational, dereference, call, subscript, and assignment-style operators,
- `constant_wrapper` itself, which either stays in compile-time wrapper space or falls back to runtime `std::__invoke`/subscript behavior,
- and the convenience variable template `cw`.

The file also defines `integer_sequence`, `make_integer_sequence`, `index_sequence`, `_IotaArray` for structured-binding-era index generation, the `in_place*` tag family, `_Nth_type`, `_Swallow_assign`, `ignore`, and sorted tag types for flat containers.

## Control Flow
Most behavior is encoded through template specialization and `constexpr` branching:

- cv-qualified `tuple_size`/`tuple_element` specializations forward to the unqualified tuple-like type only when the base form is well-formed.
- `constant_wrapper::operator()` and `operator[]` first check whether all operands are compile-time wrappers and whether the result itself can remain a `constant_wrapper`; otherwise they fall back to normal runtime invocation/subscript.
- `_Nth_type` uses either `__type_pack_element` or recursive specializations depending on compiler support.
- `integer_sequence` support grows conditionally in newer language modes, adding structured-binding protocol pieces and `_IotaArray`.

This file is therefore a compatibility layer: it uses the best available compiler builtins when present and portable template recursion when not.

## Dependencies
The header depends on `<type_traits>`, `bits/move.h`, and conditionally `bits/invoke.h`. It also relies on libstdc++ configuration macros such as `__glibcxx_constant_wrapper`, `__glibcxx_integer_sequence`, `__glibcxx_tuple_element_t`, `__glibcxx_ranges`, and `_GLIBCXX_USE_BUILTIN_TRAIT(__type_pack_element)`.

## Integration Points
This header sits beneath many other library components:

- tuple-like protocols in `tuple`, `array`, `ranges`, and structured bindings,
- metaprogramming helpers used by variant/optional/pair/tuple internals,
- `std::ignore` and `in_place*` tags used by tuple construction and sum-type APIs,
- C++26 constant-wrapper support that also appears in feature-test macro generation,
- and internal index generation used by newer pack/structured-binding facilities.

## Risks
The constant-wrapper subsystem is template-dense and operator-heavy, so it carries a high overload-resolution risk. Mistakes there can affect both compile-time expression folding and runtime fallback behavior.

The file also balances multiple compiler capability paths. Builtin-based and fallback implementations of `_Nth_type`, integer-sequence generation, and `_IotaArray` must stay behaviorally aligned across compilers and standard modes.

## Test/Build Signals
Useful build signals include:

- tuple protocol tests for cv-qualified tuple-like types,
- metaprogramming tests for `__find_uniq_type_in_pack`, integer sequences, and `_Nth_type`,
- structured-binding tests for `integer_sequence` in newer modes,
- C++26 feature tests for `constant_wrapper`,
- and consumer builds of tuple/variant/array/ranges code that depend on these utilities transitively.

This header is almost entirely compile-time infrastructure, so regressions tend to appear as substitution failures, ambiguous overloads, or incorrect constant-expression folding.
