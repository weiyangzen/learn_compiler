# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/add_volatile.h

## Purpose
Implements the libc++ C++03 `add_volatile` type transformation trait that adds a qualifier or reference/pointer form while preserving invalid-reference SFINAE rules from the standard type trait contract. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_LIBCPP_TEMPLATE_VIS`, `_Tp`.

Representative declarations include: `template <class _Tp>`; `struct _LIBCPP_TEMPLATE_VIS add_volatile {`; `typedef _LIBCPP_NODEBUG volatile _Tp type;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_ADD_VOLATILE_H`.

## Control Flow
This header participates in compile-time substitution. Instantiation follows alias templates and specializations; there is no runtime branch unless a consuming header materializes the selected type.

## Dependencies
`<__cxx03/__config>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
small trait changes can cascade widely because these headers are included by many generic facilities.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
