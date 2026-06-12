# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-locale-inst.cc

## Purpose
This file is a thin wrapper that requests locale facet instantiations using the new string ABI for `char`. It reuses the shared `locale-inst.cc` body rather than duplicating instantiation logic.

## Important APIs/Data Structures
The key configuration symbols are `_GLIBCXX_USE_CXX11_ABI 1`, `C char`, and `C_is_char`. The actual instantiated facets and helper functions come from the included `locale-inst.cc`.

## Control Flow
There is no runtime logic. At compile time the file verifies dual-ABI support and then includes the shared instantiation unit with macros set to produce new-ABI `char` locale symbols.

## Dependencies
It includes `<bits/c++config.h>` and depends entirely on `locale-inst.cc` for emitted definitions. The guard `#if ! _GLIBCXX_USE_DUAL_ABI` prevents misconfigured builds.

## Integration Points
This unit is one of the entry points that populate the new-ABI locale symbol surface, especially for facets whose interfaces involve `std::__cxx11::string`. It complements the old-ABI instantiation path and the wide-character wrapper.

## Risks
Because it is only a configuration wrapper, risks are mostly around macro selection and duplicate instantiation if the shared body’s guards are wrong. Any semantic change in `locale-inst.cc` applies here immediately.

## Test/Build Signals
Build success under dual ABI is the main signal. Link tests using locale facets with `std::__cxx11::string` constructors or return types confirm that the intended instantiations were emitted.
