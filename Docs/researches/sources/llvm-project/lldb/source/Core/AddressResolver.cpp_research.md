# Research: sources/llvm-project/lldb/source/Core/AddressResolver.cpp

## Purpose
Implements the base `AddressResolver`, which coordinates address search through a `SearchFilter` and stores resolved `AddressRange` results.

## Important APIs/Data Structures
Defines constructor/destructor, `ResolveAddressInModules`, `ResolveAddress`, `GetAddressRanges`, `GetNumberOfAddresses`, and `GetAddressRangeAtIndex`. The core data structure is `m_address_ranges`, a `std::vector<AddressRange>`.

## Control Flow
`ResolveAddressInModules` delegates to `SearchFilter::SearchInModuleList`. `ResolveAddress` delegates to `SearchFilter::Search`. Derived classes provide the search callback that appends ranges. Accessors expose the accumulated vector and individual entries.

## Dependencies
Depends on `AddressResolver.h`, `SearchFilter`, `ModuleList`, and `AddressRange`.

## Integration Points
Base class for specialized resolvers such as `AddressResolverFileLine`. Used by breakpoint/search workflows that map search criteria to concrete address ranges.

## Risks
`GetAddressRangeAtIndex` does not bounds-check, so callers must consult `GetNumberOfAddresses`. The mutable vector reference allows direct external mutation. Reusing a resolver without clearing inherited state can accumulate stale ranges unless the caller manages lifecycle.

## Test/Build Signals
Build signal is successful `lldbCore` compile/link with search infrastructure. Tests should exercise filter delegation with whole targets and module lists, derived callback accumulation, and accessor behavior.
