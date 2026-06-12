# Research: sources/linux/scripts/kconfig/lkc_proto.h

## Purpose
`lkc_proto.h` declares cross-module Kconfig prototypes for configuration I/O, symbol logic, and expression printing. It narrows the public contract included by `lkc.h`.

## Important APIs/Data Structures
- Confdata prototypes cover parse/read/write/autoconf, dirty-state callbacks, message callbacks, and warning error state.
- Symbol prototypes cover lookup, search, type names, value calculation/mutation, dependency errors, range checks, choice handling, and string value access.
- Expression prototype `expr_print()` provides generic callback-driven expression rendering.

## Control Flow
The header has no runtime flow. It provides compile-time linkage between front ends, parser/menu code, and symbol/confdata/expr implementations.

## Dependencies
It includes `stdarg.h` and relies on types declared before inclusion through `expr.h`, such as `struct symbol`, `struct menu`, `enum symbol_type`, `enum prop_type`, `tristate`, and `struct expr`.

## Integration Points
`lkc.h` includes this header after `expr.h`, making these prototypes available to most Kconfig C files. Front ends use these functions to load configs, update symbols, search, and save.

## Risks
Prototype drift between this header and implementations causes host-tool build failures. Since many declarations use pointers to shared global Kconfig structures, callers must respect ownership and mutation rules established by the implementation files.

## Test/Build Signals
Successful compilation of `conf`, `mconf`, `nconf`, and `gconf` validates the declared signatures. Runtime signals come from search, choice mutation, scalar editing, config save/load, and autoconf generation paths.
