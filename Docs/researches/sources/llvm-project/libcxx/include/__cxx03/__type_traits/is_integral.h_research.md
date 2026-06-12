# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/is_integral.h

## Purpose
Implements the libc++ C++03 `is_integral` compile-time predicate trait that classifies a type and exposes the result as an `integral_constant`-style boolean value. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__libcpp_is_integral`, `_LIBCPP_TEMPLATE_VIS`, `_Tp`.

Representative declarations include: `template <class _Tp> struct __libcpp_is_integral { enum { value = 0 }; };`; `template <> struct __libcpp_is_integral<bool> { enum { value = 1 }; };`; `template <> struct __libcpp_is_integral<char> { enum { value = 1 }; };`; `template <> struct __libcpp_is_integral<signed char> { enum { value = 1 }; };`; `template <> struct __libcpp_is_integral<unsigned char> { enum { value = 1 }; };`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_IS_INTEGRAL_H`.

Compiler/internal builtin hooks referenced: `__has_builtin`, `__is_integral`.

## Control Flow
The control flow is compile-time only: primary templates provide the default result and partial/full specializations or compiler builtins choose the final `true_type`, `false_type`, or transformed `type`.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__type_traits/remove_cv.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
