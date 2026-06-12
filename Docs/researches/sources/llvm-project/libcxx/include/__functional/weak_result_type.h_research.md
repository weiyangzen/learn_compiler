# Research: sources/llvm-project/libcxx/include/__functional/weak_result_type.h

## Purpose
Implements libc++'s internal `__weak_result_type` machinery used by legacy functional adaptors to recover `result_type`, `argument_type`, `first_argument_type`, and `second_argument_type` from callables and function types.

## Important APIs/Data Structures
Key templates are `__has_result_type_v`, `__derives_from_unary_function`, `__derives_from_binary_function`, `__maybe_derive_from_unary_function`, `__maybe_derive_from_binary_function`, `__weak_result_type_imp`, and the many `__weak_result_type` partial specializations for functions, function pointers, references, and member pointers.

## Control Flow
The primary path first detects an existing nested `result_type`, optionally derives deprecated unary/binary function typedefs when the callable structurally matches those bases, and then falls back to specialization by function signature arity. Nullary and variadic/three-plus-argument functions only expose `result_type` under the C++17-or-removed-binder-typedef compatibility guard; unary and binary forms derive from the legacy helper bases.

## Dependencies
Depends on libc++ legacy functional bases, `__invoke_result_t`, `is_same_v`, `__void_t`, and `declval` to detect callable signatures without requiring complete callables. Observed includes in this header: `__config`, `__functional/binary_function.h`, `__functional/unary_function.h`, `__type_traits/invoke.h`, `__type_traits/is_same.h`, `__type_traits/void_t.h`, `__utility/declval.h`.

## Integration Points
Used by `<functional>` internals that must preserve pre-C++20 binder/member adaptor typedef behavior while still compiling newer language modes. It bridges modern invoke traits with deprecated `unary_function`/`binary_function` compatibility.

## Risks
The main risk is standards-mode drift: exposing removed typedefs in C++20 by accident, or hiding them when `_LIBCPP_ENABLE_CXX20_REMOVED_BINDER_TYPEDEFS` is requested, changes observable legacy API. Member-pointer cv-qualified specializations are also overload-resolution sensitive.

## Test/Build Signals
Build signal is successful inclusion with deprecated-warning suppression active. Tests should exercise callables with and without nested `result_type`, unary/binary legacy base derivation, function/member-function pointers, C++17 versus C++20 removed typedef modes, and SFINAE friendliness for incomplete or non-callable types.
