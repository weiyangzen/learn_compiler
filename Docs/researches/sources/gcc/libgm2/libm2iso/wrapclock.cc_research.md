# Research: sources/gcc/libgm2/libm2iso/wrapclock.cc

## Purpose
This wrapper exposes clock and timezone-related libc functionality to ISO Modula-2 code using opaque native structures and capability-checked entry points. It focuses on `timespec` allocation/manipulation, realtime clock access, and local timezone/daylight information.

## Important APIs/data structures
- Exported time APIs: `GetTimeRealtime`, `SetTimeRealtime`, `InitTimespec`, `KillTimespec`, `GetTimespec`, `SetTimespec`.
- Exported timezone/daylight APIs: `timezone`, `istimezone`, `daylight`, `isdst`, `tzname`.
- Core native type: `struct timespec`.
- Feature macros from `config.h` and libstdc++ config: `HAVE_STRUCT_TIMESPEC`, `_GLIBCXX_USE_CLOCK_REALTIME`, `_GLIBCXX_USE_CLOCK_GETTIME_SYSCALL`, `HAVE_TM_TM_GMTOFF`, `HAVE_TZNAME`, `HAVE_DAYLIGHT`.

## Control flow
The file is dominated by compile-time feature selection. If `timespec` and realtime clock support exist, `GetTimeRealtime` and `SetTimeRealtime` call either `clock_gettime`/`clock_settime` or the raw syscalls. Without support they return `1`, which the surrounding Modula-2 code can interpret as unavailable.

The allocation helpers create and free `timespec` records when malloc support exists. `GetTimespec` and `SetTimespec` project between Modula-2 scalar values and native fields. Timezone-related functions compute the current offset and DST state by retrieving realtime seconds, converting them through `localtime_r`, and reading `tm_gmtoff`/`tm_isdst` when the platform exposes those fields. The constructor registers the module with the runtime.

## Dependencies
- `config.h` feature macros.
- POSIX time headers and optionally `sys/syscall.h`.
- `m2rts.h` for module registration.
- `malloc.h`/`stdlib.h` for allocation support.

## Integration points
- Compiled into `libm2iso`.
- Works alongside `wraptime.cc`; `wrapclock` covers `timespec`/clock APIs while `wraptime` covers `timeval`, `timezone`, and `tm`.
- Uses the common `m2iso_M2RTS_RegisterModule` constructor pattern expected by the runtime.

## Risks
- Availability is highly macro-dependent, so behavior can degrade to stubs on many targets.
- `timezone()` returns `0` if any prerequisite is missing, which conflates UTC with "unsupported."
- Returned `char *` from `tzname` exposes libc-managed storage, not owned memory.
- Allocation APIs rely on callers to free the opaque objects correctly.

## Test/build signals
- Build success depends on the probed time macros matching the actual system headers and libraries.
- Runtime tests should verify realtime read/write behavior where supported and confirm stub return codes on unsupported targets.
- `istimezone`, `isdst`, and `tzname` are good quick probes for whether the configuration macros exposed the expected timezone features.
