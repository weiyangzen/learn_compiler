# Research: sources/llvm-project/libcxx/include/__iterator/iterator.h

## Purpose
Provides the deprecated `std::iterator` base template and libc++ iterator-base compatibility wrapper.

## Important APIs/Data Structures
Defines `iterator<Category,T,Distance,Pointer,Reference>` when available and internal `__iterator_base` that conditionally derives from it in older language modes.

## Control Flow
No runtime flow; templates provide legacy typedefs for iterator adaptors while suppressing deprecation warnings as needed.

## Dependencies
Uses iterator category tags from `iterator_traits` and configuration/deprecation macros. Observed includes in this header: `__config`, `__cstddef/ptrdiff_t.h`.

## Integration Points
Inherited by several libc++ iterator adaptors to preserve classic typedefs and ABI/source compatibility.

## Risks
Availability is tied to standard mode and removal macros. Deriving or not deriving affects deprecation warnings and legacy code that expects nested typedefs.

## Test/Build Signals
Compile iterator adaptors across C++03 through C++20 modes, verify typedef presence/absence under removal macros, and check warning suppression.
