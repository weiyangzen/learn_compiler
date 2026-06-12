# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_linux.cpp

## Purpose
`sanitizer_platform_limits_linux.cpp` is a narrow Linux-specific ABI validation unit. Unlike the broader POSIX limits code, it exists specifically to include Linux kernel headers that conflict with ordinary userspace headers and to prove that sanitizer mirror structures still match the kernel-visible `stat`, AIO, and perf-event layouts that interceptors depend on.

## Important APIs/data structures
The file exports no new functions or globals. Its substantive interface is a sequence of compile-time assertions over types declared elsewhere, especially `struct __old_kernel_stat`, `struct stat`, `struct stat64`, `io_event`, `iocb`, and `perf_event_attr`. It checks the sanitizer-side constants `struct___old_kernel_stat_sz`, `struct_kernel_stat_sz`, `struct_kernel_stat64_sz`, `iocb_cmd_pread`, `iocb_cmd_pwrite`, `iocb_cmd_preadv`, and `iocb_cmd_pwritev` against the Linux kernel ABI.

The important helper macros are `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET`, which validate both whole-structure sizes and member offsets such as `io_event.data` and `iocb.aio_offset`. These assertions are the practical API this translation unit provides to the build.

## Control flow
The file is enabled only under `#if SANITIZER_LINUX`. It first includes `linux/posix_types.h` and then conditionally chooses between standard `<sys/stat.h>` and a compatibility path that temporarily aliases `ino_t`, `mode_t`, `uid_t`, and related names to kernel typedefs before including `<asm/stat.h>`. That branch handles architectures where kernel stat definitions are not safely exposed through the normal libc route.

After header setup, control flow is entirely compile-time. Architecture guards decide whether to validate `__old_kernel_stat` and `stat64`, Android guards suppress checks for unavailable `perf_event_attr` or vectored AIO opcodes, and the remainder is a straight-line list of assertions. If any native kernel type diverges from libsanitizer’s mirror declarations, compilation fails immediately.

## Dependencies
Direct dependencies are `sanitizer_platform.h`, `sanitizer_internal_defs.h`, and `sanitizer_platform_limits_posix.h`, which provide platform gating and the sanitizer-side mirror definitions being checked. The file then depends on Linux kernel headers such as `<linux/posix_types.h>`, `<asm/stat.h>` or `<sys/stat.h>`, `<linux/aio_abi.h>`, `<sys/statfs.h>`, and `<linux/perf_event.h>`. These are intentionally isolated here to avoid contaminating broader userspace-oriented translation units.

## Integration points
This file validates declarations supplied by the Linux and POSIX platform-limits headers that interceptor code uses elsewhere. It is a build-time integration point between sanitizer mirror types and the host kernel headers selected by the compiler toolchain. Because many sanitizer interceptors must parse kernel-shaped buffers or syscall results, these checks protect the rest of libsanitizer from silent ABI mismatches.

## Risks
The compatibility include path for `<asm/stat.h>` is fragile because it relies on temporarily redefining common typedef names to kernel equivalents. That is necessary for older or unusual Linux architectures, but it is also easy to break with toolchain or header changes. Another risk is coverage drift: this file validates only a focused subset of Linux ABI surfaces, so newly added sanitizer mirror types need corresponding checks here or in companion files to avoid unverified layout assumptions.

## Test/build signals
This translation unit is almost entirely build-signal by design. Every `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET` is a compile-time assertion, so success means the current Linux headers still match libsanitizer’s expectations for the validated types. The Android and architecture guards document exactly where ABI coverage differs by target, which is useful when interpreting build matrices or missing-interceptor behavior.
