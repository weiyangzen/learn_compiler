# Research: sources/linux/arch/arm64/include/asm/vdso/gettimeofday.h

## Purpose
- Implements native ARM64 vDSO timekeeping helpers, including fast hardware-counter reads and syscall fallbacks.

## Important APIs/data structures
- `gettimeofday_fallback()`, `clock_gettime_fallback()`, and `clock_getres_fallback()` are inline `svc #0` wrappers for the native syscall ABI.
- `__arch_get_hw_counter()` returns `__arch_counter_get_cntvct()` unless the clock mode is `VDSO_CLOCKMODE_NONE`.
- The optional `__arch_get_vdso_u_time_data()` override works around a GCC relocation issue on 64 KB page builds.

## Control flow
- Generic vDSO logic calls the fast counter read when the datapage mode is valid; otherwise it falls back to the syscall wrappers.
- On non-AArch64 builds the header delegates entirely to `compat_gettimeofday.h`, so this file selects native versus compat behavior at preprocessing time.

## Dependencies
- Depends on generic vDSO clocksource definitions, arch timer helpers, syscall numbers, barriers, alternative infrastructure, and sysreg accessors.

## Integration points
- Forms the architecture half of ARM64 vDSO time services for libc and user processes.

## Risks
- The native fast path assumes the architected timer is synchronized with the datapage mode; wrong mode handling causes subtle time regressions.
- The GCC and 64 KB page relocation workaround is brittle because it exists to compensate for toolchain behavior rather than architectural semantics.

## Test/build signals
- Exposes `VDSO_HAS_CLOCK_GETRES`; builds differ depending on `__aarch64__`, compiler, and page-size configuration.
