# Research: sources/linux/scripts/generate_initcall_order.pl

## Purpose
`generate_initcall_order.pl` generates a linker script that preserves initcall ordering across input object files and archives.

## Important APIs/Data Structures
Major subroutines are `get_online_processors()`, `write_results()`, `read_results()`, `find_initcalls()`, `wait_for_results()`, `process_files()`, and `generate_initcall_lds()`. Shared state tracks child jobs and per-object initcall results.

## Control Flow
The script forks worker processes up to `PARALLELISM` or online CPU count. Each worker runs `$NM --defined-only` on an object/archive, extracts `__initcall__...` symbols, sorts within the object by compiler counter, and writes result lines to the parent. The parent merges by original file index, groups by initcall level, and prints `SECTIONS` rules with ordered wildcard section entries.

## Dependencies
It requires Perl modules `IO::Handle`, `IO::Select`, and `POSIX`, plus environment variables `NM` and optionally `objtree` and `PARALLELISM`. It shells out to `getconf` and `nm`.

## Integration Points
Kernel build rules use the generated linker script to order `.initcall*.init` sections deterministically, including special handling for `con` initcalls.

## Risks
Parsing depends on the exact initcall symbol naming convention. Worker failures or malformed child output are fatal. Archive processing relies on `nm` emitting archive member headers in the expected format.

## Test/Build Signals
Use synthetic objects with multiple initcall levels and counters, then confirm generated linker script preserves input file order and per-object counter order. Build failures mentioning invalid initcall names point to symbol-pattern drift.
