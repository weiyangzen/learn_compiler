# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-wlocale-inst.cc

## Purpose
This file requests new-ABI locale facet instantiations for `wchar_t`. It is the wide-character counterpart of `cxx11-locale-inst.cc`.

## Important APIs/Data Structures
It sets `_GLIBCXX_USE_CXX11_ABI 1`, checks dual-ABI support, defines `C` as `wchar_t`, and includes `locale-inst.cc`. All concrete facet classes and helper instantiations are produced by that shared file.

## Control Flow
No runtime code is present. The only branching is preprocessor-driven: if `_GLIBCXX_USE_WCHAR_T` is not defined the file emits nothing, and if dual ABI is unavailable compilation stops.

## Dependencies
It includes `<bits/c++config.h>` and delegates implementation to `locale-inst.cc`. The wrapper depends on wide-character support being enabled in the target configuration.

## Integration Points
The emitted instantiations support wide-character locale APIs whose constructors or cached state involve new-ABI strings. This file helps keep `wchar_t` locale behavior aligned with the char-based dual-ABI surface.

## Risks
This is mostly configuration glue, so the main risks are omitted instantiations due to macro mismatches or duplicate symbols if guards in `locale-inst.cc` regress. Any semantic bug originates in the shared instantiation body, not here.

## Test/Build Signals
Builds should be validated under dual ABI with `_GLIBCXX_USE_WCHAR_T`. Link tests involving wide locale facets and new-ABI strings are the relevant confirmation.
