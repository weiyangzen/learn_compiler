# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-shim_facets.cc

## Purpose
This file implements locale facet shims that let code using one string ABI interact with facet implementations instantiated for the other ABI. It is the main dual-ABI adaptation layer for string-bearing locale facets.

## Important APIs/Data Structures
Key internal types are `locale::facet::__shim`, which reference-counts an underlying facet, and `__any_string`, which stores either `string`/`wstring` representation plus a destructor callback. The file defines shim facet classes and helpers for `numpunct`, `collate`, `time_get`, `moneypunct`, `money_get`, `money_put`, and `messages`, and finishes with `locale::facet::_M_sso_shim` / `_M_cow_shim`.

## Control Flow
The general pattern is: wrap an existing facet, forward non-string operations directly, and convert any string results or arguments through `__any_string`. Cache helpers copy grouping, true/false names, currency symbols, signs, and formatting data into ABI-neutral cache objects so callers observe the right facet behavior without knowing which ABI backed the original facet.

## Dependencies
It includes `<locale>`-related machinery through the facet types visible in this directory and throws `logic_error` if a shim is requested for an unsupported facet or an uninitialized string adapter. The file relies heavily on facet IDs and facet caches managed by `std::locale`.

## Integration Points
This is invoked when a locale contains a facet for one ABI but a caller needs the equivalent facet surface for the other ABI. It therefore sits on the boundary between locale storage, facet lookup, and any string-returning locale API.

## Risks
The largest risk is silent ABI mismatch in copied string state or cache ownership; the file manually manages raw storage, destructor callbacks, and allocated cache buffers. Unknown facet IDs are treated as hard logic errors, so facet table changes must stay synchronized with this shim registry.

## Test/Build Signals
The best signals are cross-ABI locale tests covering `truename`, `falsename`, grouping, money formatting, collation transforms, and `messages` retrieval. Build-time failures would likely surface as missing facet IDs or incorrect string-layout assumptions.
