# Research: sources/libunwind/src/hppa/Lget_proc_info.c

## Purpose
Instantiates HPPA `unw_get_proc_info()` for the local build configuration.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gget_proc_info.c`, inheriting its fallback-on-missing-DWARF behavior.

## Control Flow
No unique logic is present here; the runtime behavior is the same as the included generic HPPA implementation.

## Dependencies
Depends on `libunwind.h` and `Gget_proc_info.c`.

## Integration Points
Part of the `L*` wrapper set that exposes HPPA public APIs in the local build.

## Risks
Substantive behavior is easy to miss because it resides in the included file.

## Test/Build Signals
Indirectly validated by local HPPA proc-info queries.
