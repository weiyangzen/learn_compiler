# Research: sources/gcc/libgfortran/intrinsics/ctime.c

## Purpose
This file implements the g77 compatibility intrinsics `CTIME` and `FDATE`, producing ctime-like textual timestamps in Fortran strings.

## Important APIs/Data Structures
The internal formatter is `gf_ctime(char *s, size_t max, const time_t timev)`. Exported interfaces are `fdate`, `fdate_sub`, `PREFIX(ctime)`, and `ctime_sub`. The code uses a fixed `CTIME_BUFSZ` sized to cover extreme `tm_year` values.

## Control Flow
`gf_ctime` calls `localtime_r`, manually formats a ctime-style string with `snprintf`, and blank-fills the output on failure or overflow. `fdate`/`PREFIX(ctime)` allocate a result buffer and return its logical length; the `_sub` forms write directly into a caller-provided Fortran string. All paths normalize to the same formatter, differing only in whether they use the current time or a supplied epoch value.

## Dependencies
The file depends on `libgfortran.h`, `time_1.h`, `<string.h>`, `time`, `localtime_r`, and `snprintf`.

## Integration Points
This is a formatting bridge from C `time_t` values to Fortran fixed-length strings. It also preserves historical g77 APIs without relying on host `ctime_r`, which is intentionally avoided for portability reasons.

## Risks
The code assumes `localtime_r` behavior can be probed with `__builtin_choose_expr`, which is a portability-specific technique. Formatting is fixed to one ctime-like layout, so locale-dependent host formatting is intentionally ignored. The allocating forms require the caller/runtime to manage returned storage correctly.

## Test/Build Signals
Runtime tests should cover current-time and explicit-time forms, short destination buffers, extreme years where possible, and failure handling when time conversion APIs fail.
