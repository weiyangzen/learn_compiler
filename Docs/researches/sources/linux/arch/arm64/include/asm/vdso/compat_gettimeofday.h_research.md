# Research: sources/linux/arch/arm64/include/asm/vdso/compat_gettimeofday.h

## Purpose
- Implements compat-vDSO timekeeping hooks for 32-bit tasks running on ARM64, including syscall fallbacks and architected timer reads.

## Important APIs/data structures
- Fallback wrappers `gettimeofday_fallback()`, `clock_gettime_fallback()`, `clock_gettime32_fallback()`, `clock_getres_fallback()`, and `clock_getres32_fallback()` issue ARM `swi` calls with compat syscall numbers.
- `__arch_get_hw_counter()` reads the compat-visible architected timer with `mrrc p15` after `isb` fencing.
- `__arch_get_vdso_u_time_data()` and `vdso_clocksource_ok()` adapt generic vDSO code to ARM64 compat datapage layout and clock mode rules.

## Control flow
- The fast path checks the datapage clock mode and reads the hardware counter directly; if the mode is unsuitable or races with an update, generic vDSO code falls back to the syscall wrappers.
- A deliberate inline assembly move hides the address of `vdso_u_time_data` from the compiler to reduce expensive relocations in the compat vDSO image.

## Dependencies
- Depends on generic vDSO clocksource and time32 headers, compat syscall number headers, ARM barrier primitives, errno values, and the compat barrier override header.

## Integration points
- This header is the ARM64 compat implementation backing generic vDSO time helpers for 32-bit user space.

## Risks
- The direct counter read path is architecture-specific and relies on correct `isb` placement; mistakes can expose speculative or inconsistent time values.
- Compat syscall numbers and register assignments are ABI-sensitive because the fallback path directly issues `swi`.

## Test/build signals
- Builds only in compat vDSO configurations and advertises `VDSO_HAS_CLOCK_GETRES` and `BUILD_VDSO32`, which are visible compile-time signals for the generic vDSO framework.
