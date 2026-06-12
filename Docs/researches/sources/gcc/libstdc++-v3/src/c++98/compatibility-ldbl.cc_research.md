# Research: sources/gcc/libstdc++-v3/src/c++98/compatibility-ldbl.cc

## Purpose
This file provides compatibility support for builds using `-mlong-double-64`. It emits explicit locale facet instantiations and long-double hash symbol aliases so binaries built against that compatibility mode can continue to resolve expected symbols.

## Important APIs/Data Structures
- The file forces `_GLIBCXX_USE_CXX11_ABI 0`, signaling that it targets the old string/list ABI surface.
- Under `_GLIBCXX_LONG_DOUBLE_COMPAT`, it explicitly instantiates `num_get`, `num_put`, `money_get`, `money_put`, and associated `use_facet`, `has_facet`, and `__try_use_facet` helpers for `char` and optional `wchar_t`.
- It includes `hash-long-double-tr1-aux.cc` with `_GLIBCXX_LONG_DOUBLE_COMPAT_IMPL` defined to provide the TR1 long-double hash implementation.
- An `extern "C"` alias maps `std::hash<long double>::operator()` to the TR1 hash symbol.

## Control Flow
- There is no interesting runtime branching; the file’s primary effect is compile/link-time symbol emission.
- A hard `#error` prevents compiling this file in `__LONG_DOUBLE_128__` mode, enforcing the required ABI contract.

## Dependencies
- Includes `<locale>`, `<cmath>`, and `<tr1/functional>`.
- Depends on `_GLIBCXX_LONG_DOUBLE_COMPAT` build configuration and the included auxiliary hash implementation file.

## Integration Points
- This file is part of libstdc++’s ABI preservation surface for legacy long-double modes.
- It bridges standard and TR1 hash symbol expectations rather than duplicating the runtime implementation.

## Risks
- The ABI assumptions are extremely specific: wrong compile flags make the emitted symbols incorrect or impossible, hence the explicit compile-time guard.
- It mixes old ABI mode with explicit symbol aliasing, so refactors around hash symbols or locale facets are high risk here.

## Test/Build Signals
- The compile-time `#error` is an explicit build signal that this source must be compiled with `-mlong-double-64`.
- Validation should focus on symbol availability and ABI compatibility, not just ordinary locale/hash functionality.
