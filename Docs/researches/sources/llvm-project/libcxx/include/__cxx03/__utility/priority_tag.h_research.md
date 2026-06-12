# Research: sources/llvm-project/libcxx/include/__cxx03/__utility/priority_tag.h

## Purpose
overload-ranking tag hierarchy for selecting preferred implementation overloads through inheritance depth The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__priority_tag`.

Representative declarations include: `struct __priority_tag : __priority_tag<_Ip - 1> {};`; `struct __priority_tag<0> {};`.

Local/preprocessor macros include: `_LIBCPP___CXX03___UTILITY_PRIORITY_TAG_H`.

## Control Flow
Runtime flow, when present, is a thin inline operation such as cast, move/forward, swap, range comparison, or tag construction. Most entities are zero-state tags or compile-time helpers selected by overload resolution.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/cstddef>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Used broadly by containers, algorithms, tuple/pair, functional wrappers, and type traits as the low-level utility substrate. Integration relies on inline ABI macros and ADL-aware patterns such as unqualified `swap`.

## Risks
small trait changes can cascade widely because these headers are included by many generic facilities.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile and runtime tests for forwarding, swapping, pair protocol, range predicates, or tag dispatch as applicable.
