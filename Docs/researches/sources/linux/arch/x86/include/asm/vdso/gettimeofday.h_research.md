# Research: sources/linux/arch/x86/include/asm/vdso/gettimeofday.h

## Purpose
This header contains x86-specific vDSO support for fast time queries, including syscall fallbacks, paravirtual clock reads, Hyper-V clock reads, hardware counter selection, and nanosecond conversion rules tailored to x86 TSC behavior.

## Important APIs/data structures
- Fallback helpers `clock_gettime_fallback()`, `gettimeofday_fallback()`, `clock_getres_fallback()`, and their 32-bit compat variants call the kernel through `VDSO_SYSCALL*` macros.
- `pvclock_page` and `hvclock_page` are exported memory-mapped clock pages used when paravirtual or Hyper-V timing is enabled.
- `vread_pvclock()` reads the pvclock page using the pvclock version protocol and returns `U64_MAX` when the clock is not stable.
- `vread_hvclock()` reads the Hyper-V TSC page and also uses `U64_MAX` as the invalid marker.
- `__arch_get_hw_counter()` selects the active backend: ordered TSC, pvclock, or Hyper-V clock.
- `arch_vdso_clocksource_ok()` always returns true on x86.
- `arch_vdso_cycles_ok()` treats any value with the sign bit set as invalid, which accommodates the `U64_MAX` invalidation convention.
- `vdso_calc_ns()` converts cycles to nanoseconds and contains x86-specific handling for negative motion and overflow.

## Control flow
The intended fast path is: choose a clock mode, read a hardware or paravirtual counter, validate the result, then convert cycles to nanoseconds. If the chosen backend is disabled or unstable, helpers return `U64_MAX`, causing callers to reject the sample and eventually fall back to a syscall path. The pvclock read loop uses begin/retry sequencing around the shared data page. The nanosecond conversion path clamps backwards TSC movement by reusing the base time instead of allowing a huge unsigned delta.

## Dependencies
- Includes time UAPI types, x86 vDSO time-data declarations from `asm/vgtod.h`, syscall-number and syscall-helper headers, MSR/TSC access helpers, pvclock types, and Hyper-V timer support.
- Depends on configuration macros such as `CONFIG_PARAVIRT_CLOCK`, `CONFIG_HYPERV_TIMER`, and `CONFIG_X86_64`.
- Uses `struct vdso_time_data` and `struct vdso_clock` from the included vDSO datapage headers.

## Integration points
- Generic vDSO time code calls these architecture hooks for counter reads and cycle-to-ns conversion.
- Hypervisors integrate by populating `pvclock_page` or `hvclock_page`.
- User-facing `clock_gettime`, `gettimeofday`, `time`, and `clock_getres` vDSO entry points depend on these helpers to decide when to stay in userspace and when to fall back to syscalls.

## Risks
- The comments explicitly warn that stray loads from disabled memory-mapped clock pages can segfault; the mode checks and barriers are therefore correctness-critical.
- Handling backwards TSC motion is subtle. Removing the x86-specific delta filter would reintroduce large time jumps on systems with imperfect cross-socket TSC synchronization.
- Invalid-clock signaling reuses the sign bit; consumers must apply the same mask and validation rules consistently.
- The presence of both 64-bit and compat syscall fallbacks means ABI mistakes can surface only on non-64-bit builds.

## Test/build signals
- Build signal: the file only compiles cleanly when the surrounding vDSO data structures and hypervisor clock types match the expected APIs.
- Runtime signal: correct operation yields monotonic or near-monotonic fast time reads and reliable fallback to syscalls when paravirtual clocks are unstable.
- Hypervisor signal: pvclock and Hyper-V guests should observe valid userspace time reads without kernel traps when the backing pages are enabled and stable.
