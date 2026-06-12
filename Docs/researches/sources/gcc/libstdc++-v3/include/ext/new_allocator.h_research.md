# Research: sources/gcc/libstdc++-v3/include/ext/new_allocator.h

## Purpose
This header exposes `__gnu_cxx::new_allocator`, a thin GNU-extension wrapper around `std::__new_allocator` that guarantees allocation through global `operator new` even if `std::allocator` is configured differently.

## Important APIs/Data Structures
- `new_allocator<_Tp>`: derives from `std::__new_allocator<_Tp>`.
- Legacy `rebind<_Tp1>::other` for pre-C++20 allocator compatibility.
- Trivial default/copy/template-copy constructors.

## Control Flow
- There is almost no runtime logic in this header.
- Allocation, deallocation, and construction behavior come entirely from the `std::__new_allocator<_Tp>` base class.
- This wrapper mainly exists to publish a stable GNU extension type name and preserve older allocator conventions.

## Dependencies
- `<bits/new_allocator.h>`.
- Hosted-only extension gating through `<bits/requires_hosted.h>`.

## Integration Points
- Can be selected explicitly by users or internal code that need the classic `operator new` allocator semantics independent of `std::allocator` configuration.
- Sits alongside `malloc_allocator` as another explicit allocator backend choice.

## Risks
- Because functionality lives in the base class, behavior changes in `std::__new_allocator` propagate here.
- The file is intentionally minimal, so any assumption that it adds debugging or pooling behavior would be wrong.

## Test/Build Signals
- Main signal is that allocator-aware containers using `new_allocator` route through ordinary new/delete semantics.
- Hosted-only extension; omitted in non-hosted extension builds.
