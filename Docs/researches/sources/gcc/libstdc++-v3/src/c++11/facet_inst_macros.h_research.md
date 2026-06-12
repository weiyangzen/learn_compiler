# Research: sources/gcc/libstdc++-v3/src/c++11/facet_inst_macros.h

## Purpose
This header centralizes the macros used by the locale instantiation units to emit explicit `use_facet`, `__try_use_facet`, and `has_facet` definitions. It reduces repetitive template syntax across the locale files in this directory.

## Important APIs/Data Structures
The two exported macros are `INSTANTIATE_USE_FACET(...)` and `INSTANTIATE_FACET_ACCESSORS(...)`. They expand to explicit instantiation declarations for `__try_use_facet`, `use_facet`, and optionally `has_facet` on a given facet type.

## Control Flow
There is no runtime logic. At preprocessing time, locale source files include this header and substitute facet types into the macros, which in turn expand to the exact template definitions the build wants emitted.

## Dependencies
The header assumes it is included in a context where `locale`, `use_facet`, `has_facet`, and `__try_use_facet` are already visible. It does not include headers itself, keeping it narrowly focused on macro expansion.

## Integration Points
`locale-inst.cc`, `locale-inst-numeric.h`, and `locale-inst-monetary.h` use these macros to keep facet accessor instantiations consistent across character types and ABI variants. This header therefore affects symbol coverage for locale facet lookup APIs.

## Risks
Macro misuse could instantiate accessors in the wrong namespace or with the wrong visibility, and because the file is preprocessor-only such mistakes can be hard to audit from linker errors alone. Changes to facet accessor signatures would require coordinated updates here.

## Test/Build Signals
The main signal is successful compilation and linkage of locale accessor symbols for all intended facets. Link failures around `use_facet` or `has_facet` specializations usually point back to these macros or their call sites.
