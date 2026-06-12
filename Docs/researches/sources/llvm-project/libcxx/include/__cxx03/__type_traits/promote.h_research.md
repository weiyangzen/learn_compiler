# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/promote.h

## Purpose
numeric promotion helper used by math overloads and arithmetic traits to select promoted floating/integral result types The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__numeric_type`, `__promote`, `_Tp`, `_A1`, `_A2`, `_A3`, `__promote_imp`, `__type1`, `__type2`, `__type3`, `static_assert`, `__test`.

Representative declarations include: `class __promote {`; `using type = decltype((__test(_Args()) + ...));`; `template <class _Tp>`; `struct __numeric_type {`; `typedef decltype(__test(std::declval<_Tp>())) type;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_PROMOTE_H`.

## Control Flow
The trait forms unevaluated expressions with `declval` and selects partial specializations or overloads through SFINAE. No runtime code is expected except for tiny inline wrappers where the trait supports a callable utility.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__type_traits/is_arithmetic.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__utility/declval.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
diagnostic `static_assert`s can turn subtle substitution changes into hard compile failures.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; compile-time assertions document invalid instantiations; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
