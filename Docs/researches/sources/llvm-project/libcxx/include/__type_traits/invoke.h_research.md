# Research: sources/llvm-project/libcxx/include/__type_traits/invoke.h

## Purpose

Defines libc++ implementation support for the `invoke` type trait, providing standard trait classes, variable templates, or internal helper aliases used by generic library code.

## Important APIs and Data Structures

- Types and traits: `__invoke_result_impl`, `__is_invocable`, `__member_pointer_class_type`, `__invokable_r`, `__nothrow_invokable_r_imp`, `__invoke_result`, `__is_invocable_r`, `__invoke_void_return_wrapper`, `is_invocable`, `is_invocable_r`, `is_nothrow_invocable`, `is_nothrow_invocable_r`, `invoke_result`
- Aliases/typedefs: `type`, `__invoke_result`, `__invoke_result_t`, `__enable_if_bullet1`, `__enable_if_bullet2`, `__enable_if_bullet3`, `__enable_if_bullet4`, `__enable_if_bullet5`, `__enable_if_bullet6`, `_Result`, `__is_invocable`, `_ThisT`, `__nothrow_invokable_r`, `__nothrow_invokable`, `invoke_result_t`
- Variable-template/helper constants: `__is_invocable_v`, `__is_invocable_r_v`, `__is_nothrow_invocable_v`, `__is_nothrow_invocable_r_v`, `is_invocable_v`, `is_invocable_r_v`, `is_nothrow_invocable_v`, `is_nothrow_invocable_r_v`
- Functions/operators/helpers: `__invoke`, `__try_call`, `__test_noexcept`, `__call`, `__invoke_r`
- Template declarations: `66`
- The libc++-internal pattern is a small helper trait, alias, or boolean constant used to constrain overload sets and select optimized implementation paths.

## Control Flow

Control flow is compile-time trait selection. The header prefers compiler builtins when available, then falls back to standard-library composition or SFINAE patterns; C++17 variable templates are exposed behind `_LIBCPP_STD_VER >= 17`. Conditional surface: `_LIBCPP___TYPE_TRAITS_INVOKE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__builtin_invoke)`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_STD_VER >= 17`.

## Dependencies

Direct includes are `<__config>`, `<__type_traits/conditional.h>`, `<__type_traits/decay.h>`, `<__type_traits/enable_if.h>`, `<__type_traits/integral_constant.h>`, `<__type_traits/is_base_of.h>`, `<__type_traits/is_core_convertible.h>`, `<__type_traits/is_member_pointer.h>`, `<__type_traits/is_reference_wrapper.h>`, `<__type_traits/is_same.h>`, `<__type_traits/is_void.h>`, `<__type_traits/nat.h>`, `<__type_traits/void_t.h>`, `<__utility/declval.h>`, `<__utility/forward.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___TYPE_TRAITS_INVOKE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `__has_builtin(__builtin_invoke)`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_STD_VER >= 17`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated throughout libc++ as foundational metaprogramming infrastructure. Other headers include these granular traits to avoid pulling in the full public `<type_traits>` header and to keep compile times manageable.

## Risks

Trait correctness depends on compiler builtins, standard-version rules, incomplete-type constraints, and exact cv/ref/array/function handling. A wrong specialization can change overload sets across libc++. The `_LIBCPP_NO_SPECIALIZATIONS` marker also signals that user specialization would be nonconforming and may be assumed impossible by libc++ internals. Standard-version gates must preserve the public API expected in each C++ dialect. Builtin fallback parity should be checked across Clang, GCC, AppleClang, and other supported compilers.

## Test and Build Signals

Build signals are mostly compile-time static_assert suites for `<type_traits>` and dependent library headers across all supported dialects and compilers. Important cases include cv/ref-qualified types, arrays, functions, incomplete types where allowed, compiler-builtin and fallback paths, and C++17 `_v` variable templates.
