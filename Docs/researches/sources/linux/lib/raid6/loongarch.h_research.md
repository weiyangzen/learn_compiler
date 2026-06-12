# Research: sources/linux/lib/raid6/loongarch.h

## Purpose

Provides LoongArch RAID6 SIMD feature and FPU helpers for kernel and user-space test builds.

## Important APIs and Data Structures

- In kernel, includes CPU feature and FPU headers.
- In user space, defines HWCAP values, no-op FPU guards, and `cpu_has_lsx/lasx` via `getauxval()`.

## Control Flow

- No algorithm flow; it normalizes feature checks and FPU entry/exit names for LoongArch RAID6 files.
- User-space test builds can call the same code paths without kernel headers.

## Dependencies

Depends on `<asm/cpu-features.h>` and `<asm/fpu.h>` in kernel, or `<sys/auxv.h>` outside kernel.

## Integration Points

- Included by LoongArch syndrome and recovery implementations.
- Keeps architecture-specific capability probes out of generic `algos.c`.

## Risks

- User-space no-op FPU guards are only suitable for tests and must not leak into kernel builds.
- HWCAP fallback constants must match libc/kernel ABI values.

## Test and Build Signals

- Build signal is successful kernel and user-space compilation of LoongArch RAID6 code.
- Runtime signal is correct LSX/LASX valid callbacks on supported hardware.
