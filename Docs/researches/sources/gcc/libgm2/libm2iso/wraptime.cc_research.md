# Research: sources/gcc/libgm2/libm2iso/wraptime.cc

## Purpose
This wrapper exposes classic time APIs and native time structures to ISO Modula-2 code. It allocates and frees `timeval`, `timezone`, and `tm` records, wraps `gettimeofday`/`settimeofday` and `localtime_r`, and provides field-level accessors and mutators for the native structures.

## Important APIs/data structures
- Allocation/lifetime APIs: `InitTimeval`, `KillTimeval`, `InitTimezone`, `KillTimezone`, `InitTM`, `KillTM`.
- System-call wrappers: `gettimeofday`, `settimeofday`, `localtime_r`.
- Field readers: `GetFractions`, `GetYear`, `GetMonth`, `GetDay`, `GetHour`, `GetMinute`, `GetSecond`, `GetSummerTime`, `GetDST`.
- Field writer: `SetTimezone`, `SetTimeval`.
- Native structures: `struct timeval`, `struct timezone`, `struct tm`.

## Control flow
Every function is compiled conditionally based on `config.h` feature probes. Allocation helpers return heap-allocated native structs when both the struct and `malloc` are available; otherwise they return `NULL`. System-call wrappers forward directly to libc when available and otherwise return failure codes like `-1`.

The accessor section translates native struct fields into scalar values for Modula-2. `GetSecond` clamps a leap-second value of `60` down to `59`, which is an explicit semantic choice. `SetTimeval` writes as many `struct tm` members as the platform exposes, guarded by the `WE_HAVE_STRUCT_TM_*` macros established during configure. The constructor registers the module with the runtime.

## Dependencies
- `config.h` feature macros from `configure.ac`.
- Time-related libc headers.
- `malloc.h` for allocation.
- `m2rts.h` for runtime registration.

## Integration points
- Complements `wrapclock.cc`; this file covers `timeval` and calendar decomposition while `wrapclock` handles `timespec` and realtime clock access.
- Built into `libm2iso` and surfaced to Modula-2 through exported `m2iso_wraptime_*` symbols.
- Depends heavily on configure-time struct member probes such as `WE_HAVE_STRUCT_TM_SEC` and `WE_HAVE_STRUCT_TIMEVAL_TV_USEC`.

## Risks
- The code uses `HAVE_STRUCT_TM_TM_ZONE` as the gate for `struct timezone` operations, which is a slightly indirect feature test and could be confusing to maintain.
- Unsupported features often fail softly by returning `NULL`, `-1`, or sentinel integers, so callers must distinguish "unsupported" from real data carefully.
- Leap-second truncation in `GetSecond` intentionally discards information.

## Test/build signals
- Good configuration is visible when the expected structure- and member-specific APIs are enabled rather than compiled to stubs.
- Runtime tests should cover allocation/free cycles, `gettimeofday`/`localtime_r` round-trips, `SetTimeval`, and leap-second clamping semantics.
- Cross-platform builds are particularly important because much of the file is conditionalized.
