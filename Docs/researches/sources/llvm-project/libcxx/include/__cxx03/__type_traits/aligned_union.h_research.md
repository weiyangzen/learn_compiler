# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/aligned_union.h

## Purpose
storage layout trait that computes a suitably aligned storage buffer for one of several candidate object types The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__static_max`, `aligned_union`, `_Type0`.

Representative declarations include: `struct __static_max;`; `struct __static_max<_I0> {`; `struct __static_max<_I0, _I1, _In...> {`; `template <size_t _Len, class _Type0, class... _Types>`; `struct aligned_union {`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_ALIGNED_UNION_H`.

## Control Flow
The control flow is compile-time only: primary templates provide the default result and partial/full specializations or compiler builtins choose the final `true_type`, `false_type`, or transformed `type`.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/aligned_storage.h>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/cstddef>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
small trait changes can cascade widely because these headers are included by many generic facilities.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
