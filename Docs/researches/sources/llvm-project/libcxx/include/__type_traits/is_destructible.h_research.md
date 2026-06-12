# Research: sources/llvm-project/libcxx/include/__type_traits/is_destructible.h

## Purpose

Defines libc++ implementation support for the `is_destructible` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `is_destructible`, `__is_destructible_apply`, `__is_destructor_wellformed`, `__destructible_imp`, `__destructible_false`
- Aliases/typedefs: `type`
- Variable-template/helper constants: `is_destructible_v`
- Functions/operators/helpers: `__test`
- Template declarations: `16`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time trait selection. The header prefers compiler builtins when available, then falls back to standard-library composition or SFINAE patterns; C++17 variable templates are exposed behind `_LIBCPP_STD_VER >= 17`. Conditional surface: `_LIBCPP___TYPE_TRAITS_IS_DESTRUCTIBLE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__is_destructible)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER >= 17`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/integral_constant.h>`, `<__type_traits/is_function.h>`, `<__type_traits/is_reference.h>`, `<__type_traits/remove_all_extents.h>`, `<__utility/declval.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_IS_DESTRUCTIBLE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__is_destructible)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER >= 17`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. The `_LIBCPP_NO_SPECIALIZATIONS` marker also signals that user specialization would be nonconforming and may be assumed impossible by libc++ internals. Standard-version gates must preserve the public API expected in each C++ dialect. Builtin fallback parity should be checked across Clang, GCC, AppleClang, and other supported compilers.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
