# Research: sources/gcc/libiberty/physmem.c

## Purpose
This file provides portable queries for total and available physical memory. It tries many host-specific mechanisms in descending preference order and returns conservative fallbacks when a platform cannot report the information directly.

## Important APIs/data structures
- `physmem_total` returns total physical memory as a `double`.
- `physmem_available` returns currently available physical memory as a `double`.
- There are no custom persistent data structures; the file uses host-specific structs such as `pst_static`, `pst_dynamic`, `rminfo`, `tbl_vmstats`, `MEMORYSTATUS`, and a local `lMEMORYSTATUSEX` compatibility struct.

## Control flow
Each function is a sequence of compile-time-gated probes. On Unix-like systems it first tries `sysconf` page counts and page sizes, then platform-specific facilities such as HP-UX `pstat_*`, IRIX `sysmp`, Tru64 `getsysinfo` or `table`, BSD/Darwin `sysctl`, and AIX `_system_configuration`. On Windows it dynamically looks up `GlobalMemoryStatusEx` from `kernel32.dll` and falls back to legacy `GlobalMemoryStatus` when needed. If total memory cannot be determined, `physmem_total` returns `0`; if available memory cannot be determined, `physmem_available` guesses one quarter of total memory.

## Dependencies
It depends on a large set of configure-detected system headers and APIs, plus `libiberty.h` for `ARRAY_SIZE`. The Windows path uses `GetModuleHandle`, `GetProcAddress`, and memory-status APIs.

## Integration points
This is a standalone utility intended for higher-level heuristics, resource sizing, or reporting. It does not depend on the rest of libiberty’s process or container subsystems.

## Risks
The return type is `double`, which avoids some integer-width issues but can still lose precision on very large-memory systems. The fallback in `physmem_available` is heuristic, not measured. Several code paths depend on older vendor-specific APIs that may be correct only on the hosts configure targeted.

## Test/build signals
This file includes an explicit `#if DEBUG` test `main` that prints both values, plus an Emacs `compile-command` showing how it was expected to be built standalone: `gcc -DDEBUG -DHAVE_CONFIG_H -I.. -g -O -Wall -W physmem.c`. That is the clearest self-test/build signal among the files in this batch.
