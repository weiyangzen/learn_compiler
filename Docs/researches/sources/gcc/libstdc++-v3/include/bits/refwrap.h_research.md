# Research: sources/gcc/libstdc++-v3/include/bits/refwrap.h

## Purpose
This header implements `std::reference_wrapper` and the related `ref`/`cref` helpers used by `<functional>`. It also carries substantial compatibility scaffolding for older callable traits conventions and newer common-reference/comparison behavior.

## Important APIs and Data Structures
- `std::reference_wrapper<_Tp>` stores a single `_Tp*` and exposes `type`, conversion to `_Tp&`, `get()`, and `operator()`.
- `std::ref` and `std::cref` construct wrappers while rejecting rvalues.
- Internal trait layers include `_Mem_fn_traits`, `_Weak_result_type`, `_Reference_wrapper_base`, and `_Reference_wrapper_base_memfun`.
- When enabled by `__glibcxx_common_reference_wrapper`, `basic_common_reference` specializations integrate wrappers with common-reference deduction.
- When enabled by `__glibcxx_reference_wrapper >= 202403L`, comparison and three-way comparison operators are provided.

## Control Flow
- Construction routes through `_S_fun`, which only accepts lvalues and deletes the rvalue overload to prevent binding a wrapper to a temporary.
- `operator _Tp&()` and `get()` simply dereference the stored pointer.
- `operator()` delegates to `std::__invoke(get(), args...)`, making wrappers transparent for callable objects, functions, and member pointers.
- Legacy result-type and unary/binary-function base selection happens entirely at compile time through template specialization and SFINAE.
- `ref`/`cref` overloads return an existing wrapper unchanged instead of nesting wrappers.

## Dependencies
- Includes `bits/move.h`, `bits/invoke.h`, and `bits/stl_function.h`.
- Conditionally includes `<compare>` for C++26 comparison support.
- Uses `enable_if`, `remove_cvref`, `invoke_result`, `is_member_function_pointer`, and other type traits throughout.

## Integration Points
- This is the internal implementation behind `<functional>` reference wrappers.
- It is tightly coupled to `std::__invoke`, so callable dispatch semantics match the rest of the standard library.
- The common-reference specializations matter for Ranges and other concept-heavy generic code where wrapped references participate in type deduction.
- Older trait support (`result_type`, `argument_type`, `first_argument_type`, `second_argument_type`) preserves interoperability with legacy function object patterns.

## Risks
- The entire abstraction is about preserving reference identity; any accidental acceptance of rvalues would create immediate dangling-reference bugs.
- Pre-C++20 support deliberately inspects nested callable typedefs, while C++20 relaxes incomplete-type handling to avoid ODR-sensitive behavior.
- `operator()` contains a completeness check for object types in newer language modes, so changes around incomplete callable objects can cause build regressions.
- Comparison operators are constrained for SFINAE-friendliness; weakening those constraints would break generic code.

## Test and Build Signals
- Enabled for C++11 and later.
- Feature macros gate newer behavior: C++26 comparisons and C++20 common-reference integration.
- The file includes multiple defect-report references (`2993`, `3041`, `4071`), which indicate the most important behavioral edge cases for tests.
