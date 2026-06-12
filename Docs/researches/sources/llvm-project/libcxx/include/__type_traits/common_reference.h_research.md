# Research: sources/llvm-project/libcxx/include/__type_traits/common_reference.h

## Purpose

Defines libc++ implementation support for the `common_reference` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `__xref`, `__common_ref`, `common_reference`, `basic_common_reference`, `__common_reference_sub_bullet3`, `__common_reference_sub_bullet2`, `__common_reference_sub_bullet1`
- Aliases/typedefs: `__cond_res`, `__apply`, `__common_ref_t`, `__cv_cond_res`, `__type`, `__common_ref_C`, `__common_ref_D`, `common_reference_t`, `type`, `__basic_common_reference_t`
- Template declarations: `29`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time only: aliases, partial specializations, boolean constants, and SFINAE helpers map input types to transformed types or boolean values. Conditional surface: `_LIBCPP___TYPE_TRAITS_COMMON_REFERENCE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 20`, `__has_warning("-Winvalid-specialization")`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/add_pointer.h>`, `<__type_traits/common_type.h>`, `<__type_traits/copy_cv.h>`, `<__type_traits/copy_cvref.h>`, `<__type_traits/is_convertible.h>`, `<__type_traits/is_reference.h>`, `<__type_traits/remove_cvref.h>`, `<__type_traits/remove_reference.h>`, `<__utility/declval.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_COMMON_REFERENCE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 20`, `__has_warning("-Winvalid-specialization")`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. The `_LIBCPP_NO_SPECIALIZATIONS` marker also signals that user specialization would be nonconforming and may be assumed impossible by libc++ internals. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
