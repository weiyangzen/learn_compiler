# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/is_callable.h

## Purpose
Implements the libc++ C++03 `is_callable` compile-time predicate trait that classifies a type and exposes the result as an `integral_constant`-style boolean value. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__is_callable`, `_Func`, `defined`, `__is_callable_helper`.

Representative declarations include: `template <class _Func, class... _Args, class = decltype(std::declval<_Func>()(std::declval<_Args>()...))>`; `template <class _Func, class... _Args>`; `struct __is_callable : decltype(std::__is_callable_helper<_Func, _Args...>(0)) {};`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_IS_CALLABLE_H`.

Compiler/internal builtin hooks referenced: `__is_callable`, `__is_callable_helper`.

## Control Flow
The trait forms unevaluated expressions with `declval` and selects partial specializations or overloads through SFINAE. No runtime code is expected except for tiny inline wrappers where the trait supports a callable utility.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__utility/declval.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
