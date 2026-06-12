# Research: sources/linux/tools/perf/util/symbol_fprintf.c

## Purpose
Provides formatted printing helpers for perf symbols and DSO symbol-name lists.

## Important APIs/data structures
Implements `symbol__fprintf`, `__symbol__fprintf_symname_offs`, `symbol__fprintf_symname_offs`, `__symbol__fprintf_symname`, `symbol__fprintf_symname`, and `dso__fprintf_symbols_by_name`.

The functions operate on `struct symbol`, `struct addr_location`, `struct dso`, and `FILE *`.

## Control flow
`symbol__fprintf` prints a symbol range, binding marker, and name. `__symbol__fprintf_symname_offs` prints either the symbol name, optional offset relative to the address location, an address fallback for unknown symbols, or `[unknown]`. The wrapper functions select offset and unknown-address behavior. `dso__fprintf_symbols_by_name` iterates the DSO's sorted symbol-name array.

## Dependencies
Depends on `dso.h`, `map.h`, `symbol.h`, ELF binding constants, inttypes, and stdio.

## Integration points
Used by debug, reporting, and diagnostic paths that need stable textual symbol output. It relies on `dso__sort_by_name` or equivalent setup having populated the DSO name array before `dso__fprintf_symbols_by_name`.

## Risks
Offset calculation has separate paths for addresses inside and outside the symbol end, so callers must pass a meaningful `addr_location` and map. The name-list printer assumes the DSO symbol-name array and length are valid.

## Test/build signals
Tests should cover global/local/weak binding output, unknown symbol formatting with and without address fallback, offset formatting for in-range/out-of-range addresses, and empty/non-empty DSO name arrays.
