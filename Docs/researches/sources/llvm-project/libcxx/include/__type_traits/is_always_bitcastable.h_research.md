# Research: sources/llvm-project/libcxx/include/__type_traits/is_always_bitcastable.h

## Purpose

Defines libc++ implementation support for the `is_always_bitcastable` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `__is_always_bitcastable`
- Aliases/typedefs: `_UnqualFrom`, `_UnqualTo`
- Template declarations: `1`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time only: aliases, partial specializations, boolean constants, and SFINAE helpers map input types to transformed types or boolean values. Conditional surface: `_LIBCPP___TYPE_TRAITS_IS_ALWAYS_BITCASTABLE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/is_integral.h>`, `<__type_traits/is_same.h>`, `<__type_traits/is_trivially_copyable.h>`, `<__type_traits/remove_cv.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_IS_ALWAYS_BITCASTABLE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
