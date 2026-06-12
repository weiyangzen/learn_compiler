# Research: sources/linux/tools/perf/util/symbol_conf.h

## Purpose
Defines global configuration state controlling perf symbol loading, filtering, demangling, annotation, report formatting, symfs behavior, and address-to-line integration.

## Important APIs/data structures
Defines `enum a2l_style` and `struct symbol_conf`. The struct contains many booleans for vmlinux, modules, aliases, callchains, report display, demangling, raw trace, guest code, lazy kernel maps, data-member annotation, latency, and filtering behavior. It also stores file/path strings, configured filter strings, parsed `strlist`/`intlist` filters, symfs layout, output padding, grouping, address range, and a parallelism bitmap.

Exports the singleton `symbol_conf`.

## Control flow
The header has no executable logic. `symbol.c` initializes defaults, parses user-provided strings into lists, aligns private storage, reads kptr restrictions, and tears lists down in `symbol__exit`.

## Dependencies
Includes booleans, Linux bitmap support, and `perf.h`; forward declares list types.

## Integration points
Read and modified by symbol loading, reporting, annotation, synthetic mmap build-id behavior, and command-line option parsing. `symbol__config_symfs` updates `symfs`, layout, and build-id cache directory.

## Risks
This is a mutable global configuration object. Fields may be interpreted by many subsystems, so partial initialization or late mutation can produce inconsistent symbol resolution. The parallelism bitmap uses `MAX_NR_CPUS + 1`, with valid levels enforced in setup code.

## Test/build signals
Build coverage needs Linux bitmap macros. Runtime coverage should exercise defaults, symfs layout parsing, filter parsing, addr2line style options, no-buildid mmap behavior, and cleanup/reinitialization.
