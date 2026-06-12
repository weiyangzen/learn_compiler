# Research: sources/llvm-project/libcxx/include/__cxx03/__utility/forward.h

## Purpose
implements `std::forward` for preserving value category through forwarding references The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_Tp`, `defined`, `forward`, `static_assert`.

Representative declarations include: `template <class _Tp>`; `_LIBCPP_NODISCARD inline _LIBCPP_HIDE_FROM_ABI _Tp&&`; `template <class _Tp>`; `_LIBCPP_NODISCARD inline _LIBCPP_HIDE_FROM_ABI _Tp&&`.

Local/preprocessor macros include: `_LIBCPP___CXX03___UTILITY_FORWARD_H`.

## Control Flow
Runtime flow, when present, is a thin inline operation such as cast, move/forward, swap, range comparison, or tag construction. Most entities are zero-state tags or compile-time helpers selected by overload resolution.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/is_reference.h>`, `<__cxx03/__type_traits/remove_reference.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Used broadly by containers, algorithms, tuple/pair, functional wrappers, and type traits as the low-level utility substrate. Integration relies on inline ABI macros and ADL-aware patterns such as unqualified `swap`.

## Risks
diagnostic `static_assert`s can turn subtle substitution changes into hard compile failures.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; compile-time assertions document invalid instantiations; noexcept annotations are part of build verification; best validated by compile and runtime tests for forwarding, swapping, pair protocol, range predicates, or tag dispatch as applicable.
