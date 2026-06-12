# Research: sources/gcc/libstdc++-v3/include/bits/stl_function.h

## Purpose
This header is libstdc++'s internal repository of classic function-object machinery behind `<functional>`. It defines the standard arithmetic, comparison, logical, and bitwise functors; compatibility bases such as `unary_function` and `binary_function`; several deprecated adaptor families (`ptr_fun`, `mem_fun`, negators); and newer internal traits used to recognize transparent comparators and standard operator wrappers. The file exists to give algorithms and containers a uniform callable vocabulary across language modes from pre-C++11 through C++23 and later extensions.

## Important APIs/Data Structures
- Compatibility base types:
  - `unary_function<_Arg, _Result>`
  - `binary_function<_Arg1, _Arg2, _Result>`
- Arithmetic functors:
  - `plus`, `minus`, `multiplies`, `divides`, `modulus`, `negate`
  - `void` specializations support heterogeneous forwarding and expose `is_transparent`
- Comparison functors:
  - `equal_to`, `not_equal_to`, `greater`, `less`, `greater_equal`, `less_equal`
  - Pointer partial specializations use `__UINTPTR_TYPE__` ordering outside constant evaluation
  - `void` specializations contain overload-detection logic to avoid ambiguous pointer comparisons
- Logical and bitwise functors:
  - `logical_and`, `logical_or`, `logical_not`
  - `bit_and`, `bit_or`, `bit_xor`, `bit_not`
- Deprecated adaptor families:
  - `unary_negate`, `binary_negate`, `not1`, `not2`
  - `pointer_to_unary_function`, `pointer_to_binary_function`, `ptr_fun`
  - `mem_fun_t`, `const_mem_fun_t`, `mem_fun_ref_t`, `mem_fun1_t`, and related helpers
- Internal utility functors:
  - `_Identity`, `_Select1st`, `_Select2nd`
- Internal traits/concepts:
  - `__has_is_transparent`, `__has_is_transparent_t`, `__transparent_comparator`
  - `__not_container_iterator`, `__heterogeneous_key`
  - `__is_std_op_template`, `__is_std_op_wrapper`

## Control Flow
1. The file first establishes legacy adaptable-function bases so older binders and adaptors can recover `argument_type` and `result_type`.
2. It then defines the main operator wrappers in layers:
   - typed functors for homogeneous arguments
   - `void` specializations that forward arbitrary argument types and advertise heterogenous lookup via `is_transparent`
   - pointer-specific comparison specializations for total ordering of pointers in non-constant-evaluated code
3. Deprecated adaptor sections wrap predicates, free-function pointers, and member-function pointers into callable objects by storing the underlying predicate or function pointer and dispatching through `operator()`.
4. The file ends with traits that let later library code detect transparent comparators, recognize heterogenous erasure candidates in associative containers, and identify whether a type is one of the standard operator wrappers.

## Dependencies
- Direct includes:
  - `<bits/move.h>` for forwarding and move support in `void` specializations
  - `<concepts>` in C++20 mode for internal comparator concepts
- Compile-time dependencies on feature macros such as `__glibcxx_transparent_operators`, `__glibcxx_associative_heterogeneous_erasure`, and `__cpp_concepts`
- Backward integration with `<backward/binders.h>` when deprecated binder support remains enabled

## Integration Points
- Algorithms use these functors as default or user-supplied operations, especially arithmetic and relational wrappers.
- Ordered and unordered associative containers depend on `is_transparent` detection and `__heterogeneous_key` support for heterogenous lookup and erasure.
- Legacy code paths in libstdc++ still rely on `unary_function`/`binary_function` metadata and the deprecated pointer/member-function adaptors for ABI and extension compatibility.
- `_Identity`, `_Select1st`, and `_Select2nd` are internal building blocks for container node/value handling, especially map-like key extraction.

## Risks
- The file carries a large compatibility burden: deprecated APIs remain present as extensions, so cleanup is constrained by ABI and source compatibility.
- Pointer comparison functors deliberately bypass ordinary relational semantics by casting to integer types outside constant evaluation; this is practical for total ordering but subtle.
- The `void` comparator specializations use SFINAE and concept gates to avoid overload traps; changes here can easily break heterogenous lookup or create ambiguous calls.
- Because the file spans old and new language models, conditional compilation can hide divergent behavior between standard modes.

## Test/Build Signals
- This header is transitively included by `<functional>`, so any standard library build validates its declarations across many language modes.
- Feature-test and standard-mode macros indicate active maintenance for C++14 transparent operators, C++20 concepts, and C++23 heterogeneous associative operations.
- The heavy use of `constexpr`, `noexcept`, and forwarding in operator wrappers suggests regression risk is usually caught by compile-time conformance tests rather than standalone runtime tests.
