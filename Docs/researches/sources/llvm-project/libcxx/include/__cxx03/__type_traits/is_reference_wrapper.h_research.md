# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/is_reference_wrapper.h

## Purpose
Implements the libc++ C++03 `is_reference_wrapper` compile-time predicate trait that classifies a type and exposes the result as an `integral_constant`-style boolean value. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__is_reference_wrapper_impl`, `__is_reference_wrapper`, `_Tp`.

Representative declarations include: `template <class _Tp>`; `struct __is_reference_wrapper_impl : public false_type {};`; `template <class _Tp>`; `struct __is_reference_wrapper_impl<reference_wrapper<_Tp> > : public true_type {};`; `template <class _Tp>`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_IS_REFERENCE_WRAPPER_H`.

Compiler/internal builtin hooks referenced: `__is_reference_wrapper`, `__is_reference_wrapper_impl`.

## Control Flow
The control flow is compile-time only: primary templates provide the default result and partial/full specializations or compiler builtins choose the final `true_type`, `false_type`, or transformed `type`.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__fwd/functional.h>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__type_traits/remove_cv.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; reference-wrapper handling must preserve reference semantics instead of accidentally copying objects.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
