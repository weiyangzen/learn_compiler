# Research: sources/gcc/libphobos/libdruntime/etc/valgrind/valgrind_.c

## Purpose
This file exposes a C bridge from druntime to Valgrind memory-checking macros so the GC and runtime can annotate memory accessibility and validity during instrumented runs.

## Important APIs/data structures
- Exported functions: `_d_valgrind_make_mem_noaccess`, `_d_valgrind_make_mem_undefined`, `_d_valgrind_make_mem_defined`, `_d_valgrind_get_vbits`, `_d_valgrind_set_vbits`, `_d_valgrind_disable_addr_reporting_in_range`, `_d_valgrind_enable_addr_reporting_in_range`.
- Uses Valgrind macro APIs such as `VALGRIND_MAKE_MEM_NOACCESS`, `VALGRIND_GET_VBITS`, and `VALGRIND_DISCARD`.
- Compatibility macro layer aliases older Valgrind names where necessary.

## Control flow
- Entire implementation is gated behind `ENABLE_VALGRIND_CHECKING`.
- Each exported wrapper forwards directly to the corresponding Valgrind macro, discarding tool-specific return tokens where appropriate.
- Header selection prefers `<valgrind/memcheck.h>`, then `<memcheck.h>`, then `<valgrind.h>`.

## Dependencies
- Depends on `config.h` definitions generated at configure time.
- Requires whichever Valgrind headers the configure probes discovered.
- Uses standard integer/header feature macros only when available.

## Integration points
- Built as one of the druntime C sources.
- Supports druntime GC/debug paths compiled with `-fdebug=VALGRIND` and the configure-side valgrind feature checks.

## Risks
- Header/API compatibility is handled with fallback macros, but older or unusual Valgrind installs can still miss expected semantics.
- When valgrind checking is disabled, the file contributes no runtime behavior, so higher-level callers must be conditionally compiled too.
- This file was explicitly patched for GDC relative to upstream DMD, so future sync work can regress compiler compatibility.

## Test/build signals
- Strong configure/build coupling: compile success depends on `config.h` macros emitted by `DRUNTIME_LIBRARIES_VALGRIND`.
- The presence of stub compatibility macros indicates support for multiple Valgrind header vintages rather than one fixed tool version.
