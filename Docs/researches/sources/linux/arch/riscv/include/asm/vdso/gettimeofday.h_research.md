# Research: sources/linux/arch/riscv/include/asm/vdso/gettimeofday.h

## Purpose
Defines the RISC-V vDSO-side interface for `gettimeofday.h`, where kernel-exported fast paths are shared with userspace stubs.

## Important APIs/Data Structures
- Callable helpers and entry points include `gettimeofday_fallback`, `clock_gettime_fallback`, `clock_getres_fallback`, `__arch_get_hw_counter`.
- Key types or ABI containers include `struct __kernel_old_timeval`, `struct timezone`, `struct __kernel_timespec`, `struct vdso_time_data`.
- Notable constants or macros include `__ASM_VDSO_GETTIMEOFDAY_H`, `VDSO_HAS_CLOCK_GETRES`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `gettimeofday_fallback`, `clock_gettime_fallback`, `clock_getres_fallback`, `__arch_get_hw_counter` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_GENERIC_TIME_VSYSCALL` select variants.

## Dependencies
- Explicit includes: `asm/barrier.h`, `asm/unistd.h`, `asm/csr.h`, `uapi/linux/time.h`.
- Compile-time behavior is gated by `CONFIG_GENERIC_TIME_VSYSCALL`.

## Integration Points
Integrated with the RISC-V vDSO build and with userspace fast paths such as time or random-number helpers. The kernel and vDSO images must agree on these definitions exactly.

## Risks
vDSO contracts are brittle because they cross the kernel/userspace boundary without a syscall. Mismatched structures, unsupported instructions, or bad fallback assumptions usually surface as subtle userspace breakage.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_GENERIC_TIME_VSYSCALL` is enabled and the corresponding RISC-V code paths are compiled or exercised.
