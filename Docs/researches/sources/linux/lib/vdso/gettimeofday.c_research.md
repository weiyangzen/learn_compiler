# Research: sources/linux/lib/vdso/gettimeofday.c

## Purpose
This file implements generic userspace vDSO time functions for `clock_gettime`, `gettimeofday`, optional `time`, and optional `clock_getres`, with fallback to architecture-provided syscalls when vDSO data cannot satisfy a request.

## Important APIs/Data Structures
Important helpers include `vdso_calc_ns()`, `vdso_get_timestamp()`, `do_hres()`, `do_hres_timens()`, `do_coarse()`, `do_coarse_timens()`, `do_aux()`, `__cvdso_clock_gettime_common()`, `__cvdso_clock_gettime_data()`, `__cvdso_gettimeofday_data()`, `__cvdso_time_data()`, and `__cvdso_clock_getres_common()`. It uses `struct vdso_time_data`, `struct vdso_clock`, `struct vdso_timestamp`, clock masks such as `VDSO_HRES`, `VDSO_COARSE`, `VDSO_RAW`, and architecture hooks from `asm/vdso/gettimeofday.h`.

## Control Flow
For high-resolution clocks, the code reads a sequence counter, obtains a hardware counter through `__arch_get_hw_counter()`, computes nanoseconds from cycle deltas, and retries on sequence changes. Coarse clocks read base seconds/nanoseconds directly under the sequence protocol. Time namespace variants switch to the real vvar page for base data and add namespace offsets. Auxiliary clocks are handled only when configured and enabled. Public `__cvdso_*` wrappers call the common path and invoke fallback functions when the clock id is invalid, unsupported, disabled, or the clocksource/cycle read is unusable.

## Dependencies
The file depends on vDSO datapage structures, clocksource math helpers, namespace offsets, optional aux clocks, architecture hardware-counter and fallback functions, and config options such as `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT`, `BUILD_VDSO32`, `VDSO_HAS_TIME`, and `VDSO_HAS_CLOCK_GETRES`.

## Integration Points
Architecture vDSO code includes or wraps these generic functions after providing required asm hooks. The `[vvar]` data pages installed by `datastore.c` provide the clock data read here.

## Risks
This is a hot path, so overflow protection, sequence retry loops, and division placement are carefully arranged. Invalid clock IDs must not shift by negative values. Time namespace handling must avoid mixing namespace offsets with namespace data pages incorrectly. Fallback behavior is required for unsupported clocks or unstable cycle reads.

## Test/Build Signals
Build success means the architecture supplied all required hooks. Runtime signals include vDSO time matching syscall results within expected tolerances, correct fallback for unsupported clocks, correct 32-bit wrappers when enabled, and stable behavior under time namespaces.
