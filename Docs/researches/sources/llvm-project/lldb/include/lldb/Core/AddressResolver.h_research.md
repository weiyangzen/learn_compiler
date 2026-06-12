# Research: sources/llvm-project/lldb/include/lldb/Core/AddressResolver.h

## Purpose
Declares an abstract `Searcher` that resolves non-breakpoint address queries, such as function or source locations, into `AddressRange` results.

## Important APIs/Data Structures
`AddressResolver` defines `MatchType` and stores `std::vector<AddressRange> m_address_ranges`. APIs include `ResolveAddress`, `ResolveAddressInModules`, pure `GetDescription`, `GetAddressRanges`, `GetNumberOfAddresses`, and indexed range access.

## Control Flow
A search filter drives the resolver's `SearchCallback` at the depth requested by the concrete resolver. Matches append address ranges to `m_address_ranges`, which callers then inspect.

## Dependencies
Depends on `AddressRange`, `SearchFilter`, `ModuleList`, and `Stream`.

## Integration Points
Used by command/API paths that need addresses without creating breakpoints. `AddressResolverFileLine` is a concrete source-location resolver.

## Risks
Results accumulate in the resolver object, so callers must understand whether an instance is reused. Concrete resolvers must request the correct search depth or miss matches.

## Test/Build Signals
Address resolver tests, source/function lookup tests, and command/API paths that resolve addresses indirectly exercise this base.
