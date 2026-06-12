# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/is_equality_comparable.h

## Purpose
Implements the libc++ C++03 `is_equality_comparable` compile-time predicate trait that classifies a type and exposes the result as an `integral_constant`-style boolean value. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__is_equality_comparable`, `__libcpp_is_trivially_equality_comparable_impl`, `_Tp`, `_Up`, `__libcpp_is_trivially_equality_comparable`.

Representative declarations include: `template <class _Tp, class _Up, class = void>`; `struct __is_equality_comparable : false_type {};`; `template <class _Tp, class _Up>`; `struct __is_equality_comparable<_Tp, _Up, __void_t<decltype(std::declval<_Tp>() == std::declval<_Up>())> > : true_type {`; `template <class _Tp, class _Up, class = void>`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_IS_EQUALITY_COMPARABLE_H`.

Compiler/internal builtin hooks referenced: `__has_builtin`, `__is_equality_comparable`, `__is_trivially_equality_comparable`.

## Control Flow
The trait forms unevaluated expressions with `declval` and selects partial specializations or overloads through SFINAE. No runtime code is expected except for tiny inline wrappers where the trait supports a callable utility.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__type_traits/is_integral.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/is_signed.h>`, `<__cxx03/__type_traits/is_void.h>`, `<__cxx03/__type_traits/remove_cv.h>`, `<__cxx03/__type_traits/void_t.h>`, `<__cxx03/__utility/declval.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; SFINAE conditions must stay narrow so overload sets remain compatible with standard wording.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
