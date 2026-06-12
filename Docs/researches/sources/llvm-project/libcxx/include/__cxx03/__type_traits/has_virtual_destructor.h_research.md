# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/has_virtual_destructor.h

## Purpose
predicate trait exposing compiler support for detecting virtual destructors The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_LIBCPP_TEMPLATE_VIS`, `_Tp`.

Representative declarations include: `template <class _Tp>`; `struct _LIBCPP_TEMPLATE_VIS has_virtual_destructor : public integral_constant<bool, __has_virtual_destructor(_Tp)> {};`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_HAS_VIRTUAL_DESTRUCTOR_H`.

Compiler/internal builtin hooks referenced: `__has_virtual_destructor`.

## Control Flow
The control flow is compile-time only: primary templates provide the default result and partial/full specializations or compiler builtins choose the final `true_type`, `false_type`, or transformed `type`.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/integral_constant.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
