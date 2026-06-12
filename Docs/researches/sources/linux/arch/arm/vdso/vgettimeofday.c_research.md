# Research: sources/linux/arch/arm/vdso/vgettimeofday.c

## Purpose
This file provides the ARM vDSO entry points for fast time-related user-space calls. It is a thin ABI wrapper around generic compat vDSO time helpers.

## Important APIs/data structures
- Exported vDSO functions:
  - `__vdso_clock_gettime()`
  - `__vdso_clock_gettime64()`
  - `__vdso_gettimeofday()`
  - `__vdso_clock_getres()`
  - `__vdso_clock_getres_time64()`
- Stub unwind symbols:
  - `__aeabi_unwind_cpp_pr0()`
  - `__aeabi_unwind_cpp_pr1()`
  - `__aeabi_unwind_cpp_pr2()`
- Delegated generic helpers:
  - `__cvdso_clock_gettime32()`
  - `__cvdso_clock_gettime()`
  - `__cvdso_gettimeofday()`
  - `__cvdso_clock_getres_time32()`
  - `__cvdso_clock_getres()`

## Control flow
- Each public `__vdso_*` function is a direct wrapper that forwards its arguments to the generic compat vDSO implementation and returns that result unchanged.
- The unwind functions are empty definitions included solely to satisfy GCC-emitted references in this freestanding shared object.

## Dependencies
- Generic vDSO time code from `<vdso/gettime.h>`.
- ARM vDSO ABI declarations from `<asm/vdso.h>`.
- Legacy and 64-bit time structures from `<linux/time.h>` and related headers.

## Integration points
- Symbols are exported by `vdso.lds.S` under version `LINUX_2.6`.
- Compiled into the ARM vDSO shared object by `arch/arm/vdso/Makefile`.
- Used directly from user space instead of taking a syscall when the kernel maps the vDSO.

## Risks
- Wrapper logic is simple, but ABI mismatches between the declared entry points and generic helper signatures would break user-space calls.
- The file carries both legacy 32-bit and newer time64 entry points, so compatibility behavior matters.

## Test/build signals
- Successful link against generic compat vDSO helpers.
- Runtime validation is correct user-space resolution and behavior for `clock_gettime`, `gettimeofday`, and `clock_getres` through the vDSO path.
