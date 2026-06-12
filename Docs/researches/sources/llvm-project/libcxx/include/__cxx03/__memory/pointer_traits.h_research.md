# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/pointer_traits.h

## Purpose
Implements `std::pointer_traits` and related address conversion helpers for raw and fancy pointers.

## Important APIs/Data Structures
`pointer_traits<Ptr>`, raw-pointer specialization, `element_type`, `difference_type`, `rebind`, `pointer_to`, and internal `__to_address` overloads are the central APIs.

## Control Flow
The primary template detects nested pointer typedefs or template structure to derive element and rebind types. Raw pointers use direct aliases and `std::addressof`. `__to_address` recursively calls `operator->` for fancy pointers until it reaches a raw pointer.

## Dependencies
Depends on `addressof`, type traits, `declval`, and libc++ configuration; fancy pointer behavior depends on user-provided nested types or `operator->`.

## Integration Points
Allocator traits, containers, smart pointers, and uninitialized algorithms use pointer traits to remain generic over allocator pointer types.

## Risks
Fancy pointer support is SFINAE-heavy; incorrect detection can make valid allocators ill-formed or choose the wrong raw address. Recursive `operator->` paths assume well-behaved fancy pointers.

## Test/Build Signals
Build signals are successful use with raw pointers and custom allocator pointers. Test signals include `pointer_to`, rebind aliases, missing nested typedef fallbacks, `__to_address` recursion, const element rebinding, and invalid fancy pointer diagnostics.
