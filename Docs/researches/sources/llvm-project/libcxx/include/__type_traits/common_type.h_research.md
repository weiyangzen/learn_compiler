# Research: sources/llvm-project/libcxx/include/__type_traits/common_type.h

## Purpose

Defines libc++ implementation support for the `common_type` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `common_type`, `__common_type3`, `__common_type2_imp`, `__common_type_impl`, `__common_types`
- Aliases/typedefs: `__common_type_t`, `__cond_type`, `type`, `common_type_t`
- Template declarations: `19`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time trait selection. The header prefers compiler builtins when available, then falls back to standard-library composition or SFINAE patterns; C++17 variable templates are exposed behind `_LIBCPP_STD_VER >= 17`. Conditional surface: `_LIBCPP___TYPE_TRAITS_COMMON_TYPE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__builtin_common_type)`, `_LIBCPP_STD_VER >= 20`, `_LIBCPP_STD_VER >= 14`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/conditional.h>`, `<__type_traits/decay.h>`, `<__type_traits/is_same.h>`, `<__type_traits/remove_cvref.h>`, `<__type_traits/type_identity.h>`, `<__type_traits/void_t.h>`, `<__utility/declval.h>`, `<__utility/empty.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_COMMON_TYPE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__builtin_common_type)`, `_LIBCPP_STD_VER >= 20`, `_LIBCPP_STD_VER >= 14`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. Standard-version gates must preserve the public API expected in each C++ dialect. Builtin fallback parity should be checked across Clang, GCC, AppleClang, and other supported compilers.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
