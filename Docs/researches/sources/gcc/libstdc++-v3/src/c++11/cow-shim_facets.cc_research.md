# Research: sources/gcc/libstdc++-v3/src/c++11/cow-shim_facets.cc

## Purpose
Compiles the locale shim facet implementation under the old copy-on-write string ABI by reusing `cxx11-shim_facets.cc`.

## Important APIs/data structures
- Sets `_GLIBCXX_USE_CXX11_ABI 0`.
- Includes `cxx11-shim_facets.cc`, which supplies the actual shim facet logic.

## Control flow
- There is no independent runtime logic here; the file exists to compile the shared shim implementation under a different ABI setting.

## Dependencies
- Depends entirely on the included `cxx11-shim_facets.cc` source.
- Only meaningful in dual-ABI builds.

## Integration points
- `src/c++11/Makefile.am` explicitly ties `cow-shim_facets.{lo,o}` rebuilds to `cxx11-shim_facets.cc`.
- Part of the dual-ABI source set used to preserve old-ABI locale/facet behavior.

## Risks
- Any change in the included implementation affects both ABI variants; this wrapper relies on preprocessor state alone to differentiate behavior.
- Debugging symbol or behavior issues can be confusing because the logic lives in another translation unit.

## Test/build signals
- Present in `cxx11_abi_sources` when dual ABI is enabled and has explicit rebuild dependency wiring in `Makefile.am`.
- Validation is indirect through locale/facet behavior and symbol availability under the old ABI.
