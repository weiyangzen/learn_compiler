# Research: sources/llvm-project/libcxx/include/__type_traits/is_base_of.h

## Purpose

Defines libc++ implementation support for the `is_base_of` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `is_base_of`, `is_virtual_base_of`
- Variable-template/helper constants: `is_base_of_v`, `is_virtual_base_of_v`
- Functions/operators/helpers: `__builtin_is_virtual_base_of`
- Template declarations: `4`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time trait selection. The header prefers compiler builtins when available, then falls back to standard-library composition or SFINAE patterns; C++17 variable templates are exposed behind `_LIBCPP_STD_VER >= 17`. Conditional surface: `_LIBCPP___TYPE_TRAITS_IS_BASE_OF_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER >= 26`, `__has_builtin(__builtin_is_virtual_base_of)`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/integral_constant.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_IS_BASE_OF_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER >= 26`, `__has_builtin(__builtin_is_virtual_base_of)`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. The `_LIBCPP_NO_SPECIALIZATIONS` marker also signals that user specialization would be nonconforming and may be assumed impossible by libc++ internals. Standard-version gates must preserve the public API expected in each C++ dialect. Builtin fallback parity should be checked across Clang, GCC, AppleClang, and other supported compilers.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
