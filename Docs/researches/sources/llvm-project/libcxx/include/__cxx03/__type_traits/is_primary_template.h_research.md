# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/is_primary_template.h

## Purpose
Implements the libc++ C++03 `is_primary_template` compile-time predicate trait that classifies a type and exposes the result as an `integral_constant`-style boolean value. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_Tp`, `__test_for_primary_template`, `__is_primary_template`.

Representative declarations include: `template <class _Tp>`; `using __test_for_primary_template = __enable_if_t<_IsSame<_Tp, typename _Tp::__primary_template>::value>;`; `template <class _Tp>`; `using __is_primary_template = _IsValidExpansion<__test_for_primary_template, _Tp>;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_IS_PRIMARY_TEMPLATE_H`.

Compiler/internal builtin hooks referenced: `__is_primary_template`.

## Control Flow
This header participates in compile-time substitution. Instantiation follows alias templates and specializations; there is no runtime branch unless a consuming header materializes the selected type.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/is_valid_expansion.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; SFINAE conditions must stay narrow so overload sets remain compatible with standard wording.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
