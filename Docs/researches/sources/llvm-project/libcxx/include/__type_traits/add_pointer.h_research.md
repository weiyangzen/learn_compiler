# Research: sources/llvm-project/libcxx/include/__type_traits/add_pointer.h

## Purpose

Defines libc++ implementation support for the `add_pointer` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `add_pointer`, `__add_pointer_impl`
- Aliases/typedefs: `type`, `__add_pointer_t`, `add_pointer_t`
- Template declarations: `8`
- The standard-facing pattern is a trait deriving from `integral_constant`/`bool_constant`, usually with `_v` variable templates enabled for C++17 and later.

## Control Flow

Control flow is compile-time only: aliases, partial specializations, boolean constants, and SFINAE helpers map input types to transformed types or boolean values. Conditional surface: `_LIBCPP___TYPE_TRAITS_ADD_POINTER_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `!defined(_LIBCPP_WORKAROUND_OBJCXX_COMPILER_INTRINSICS)`, `_LIBCPP_COMPILER_GCC`, `_LIBCPP_STD_VER >= 14`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/is_referenceable.h>`, `<__type_traits/is_void.h>`, `<__type_traits/remove_reference.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_ADD_POINTER_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `!defined(_LIBCPP_WORKAROUND_OBJCXX_COMPILER_INTRINSICS)`, `_LIBCPP_COMPILER_GCC`, `_LIBCPP_STD_VER >= 14`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. The `_LIBCPP_NO_SPECIALIZATIONS` marker also signals that user specialization would be nonconforming and may be assumed impossible by libc++ internals. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
