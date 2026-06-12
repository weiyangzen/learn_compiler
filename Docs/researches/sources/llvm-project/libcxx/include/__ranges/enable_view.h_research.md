# Research: sources/llvm-project/libcxx/include/__ranges/enable_view.h

## Purpose
Defines `view_base`, forward-declares `view_interface`, and implements the `enable_view` customization variable.

## Important APIs/Data Structures
`view_base` is an empty marker. `enable_view<T>` is true when `T` derives from `view_base` or from `view_interface<...>` as detected by an internal overload probe.

## Control Flow
All behavior is compile-time trait evaluation. The internal `__is_derived_from_view_interface` declaration allows `enable_view` to detect view-interface-derived classes without needing full definitions.

## Dependencies
Uses `derived_from`, `same_as`, class traits, and cv removal.

## Integration Points
The `ranges::view` concept in `concepts.h` depends on this variable. Every view implementation inheriting `view_interface` or `view_base` is recognized through it.

## Risks
The detection intentionally excludes cv-qualified specializations by requiring same-as after cv removal in the forward declaration constraints. Incorrect detection can make view adaptors store or forward types incorrectly.

## Test/Build Signals
Compile tests should cover classes deriving from `view_base`, from `view_interface`, unrelated ranges, cv-qualified types, and custom specializations if supported elsewhere.
