# Research: sources/llvm-project/libcxx/include/__cxx03/__utility/swap.h

## Purpose
implements `std::swap`, array swap, and swappability support hooks used by utility and container code The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_Tp`, `__swap_result_t`, `swap`, `__t`, `move`.

Representative declarations include: `using __swap_result_t = void;`; `template <class _Tp>`; `inline _LIBCPP_HIDE_FROM_ABI __swap_result_t<_Tp> swap(_Tp& __x, _Tp& __y) {`; `template <class _Tp, size_t _Np, __enable_if_t<__is_swappable_v<_Tp>, int> >`; `inline _LIBCPP_HIDE_FROM_ABI void swap(_Tp (&__a)[_Np], _Tp (&__b)[_Np]) {`.

Local/preprocessor macros include: `_LIBCPP___CXX03___UTILITY_SWAP_H`.

Compiler/internal builtin hooks referenced: `__is_swappable_v`.

## Control Flow
Runtime flow, when present, is a thin inline operation such as cast, move/forward, swap, range comparison, or tag construction. Most entities are zero-state tags or compile-time helpers selected by overload resolution.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/is_assignable.h>`, `<__cxx03/__type_traits/is_constructible.h>`, `<__cxx03/__type_traits/is_nothrow_assignable.h>`, `<__cxx03/__type_traits/is_nothrow_constructible.h>`, `<__cxx03/__type_traits/is_swappable.h>`, `<__cxx03/__utility/declval.h>`, `<__cxx03/__utility/move.h>`, `<__cxx03/cstddef>`, `<__cxx03/__undef_macros>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_PUSH_MACROS`, `_LIBCPP_POP_MACROS`.

## Integration Points
Used broadly by containers, algorithms, tuple/pair, functional wrappers, and type traits as the low-level utility substrate. Integration relies on inline ABI macros and ADL-aware patterns such as unqualified `swap`.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; SFINAE conditions must stay narrow so overload sets remain compatible with standard wording.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile and runtime tests for forwarding, swapping, pair protocol, range predicates, or tag dispatch as applicable.
