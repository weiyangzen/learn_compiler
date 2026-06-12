# Research: sources/linux/arch/loongarch/vdso/vgettimeofday.c

## Purpose
This file exports LoongArch vDSO wrappers for time-related user-space APIs, delegating to the generic common-vDSO gettime implementations.

## Important APIs/data structures
- `__vdso_clock_gettime(clockid_t clock, struct __kernel_timespec *ts)`.
- `__vdso_gettimeofday(struct __kernel_old_timeval *tv, struct timezone *tz)`.
- `__vdso_clock_getres(clockid_t clock_id, struct __kernel_timespec *res)`.
- Generic helpers `__cvdso_clock_gettime()`, `__cvdso_gettimeofday()`, `__cvdso_clock_getres()`.

## Control flow
- Each exported function is a direct wrapper around the corresponding common-vDSO helper.

## Dependencies
- Generic vDSO gettime support from `vdso/gettime.h`.
- Linux userspace-visible time structures and types.

## Integration points
- Exported conditionally by the vDSO linker script when `CONFIG_GENERIC_GETTIMEOFDAY` is enabled.
- Forms the architecture ABI surface for fast time queries from user space.

## Risks
- Very small wrapper layer; ABI drift between the LoongArch exports and the common-vDSO helper signatures would break user-space time calls.

## Test/build signals
- Runtime signals: `clock_gettime()`, `gettimeofday()`, and `clock_getres()` should succeed through the vDSO without requiring a syscall in supported cases.
