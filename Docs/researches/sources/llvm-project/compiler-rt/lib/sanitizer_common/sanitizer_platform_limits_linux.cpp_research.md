# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_linux.cpp

## Purpose
`sanitizer_platform_limits_linux.cpp` validates Linux kernel-facing ABI mirror definitions that are awkward to check in normal POSIX platform-limits code. It is separated into its own compilation unit because Linux kernel headers can conflict with userspace headers included elsewhere.

## Important APIs/data structures
This file does not define runtime APIs for consumers. Its important surface is build-time validation of sanitizer mirror definitions declared in `sanitizer_platform_limits_posix.h`.

The checked data structures and constants include `struct___old_kernel_stat_sz`, `struct_kernel_stat_sz`, i386 `struct_kernel_stat64_sz`, `io_event`, `iocb`, `__sanitizer_perf_event_attr`, and AIO command constants `iocb_cmd_pread`, `iocb_cmd_pwrite`, `iocb_cmd_preadv`, and `iocb_cmd_pwritev`.

## Control flow
The entire file is compiled only when `SANITIZER_LINUX` is true. It includes `sanitizer_internal_defs.h` and `sanitizer_platform_limits_posix.h`, then carefully includes Linux and system headers. For most architectures it temporarily maps userspace type names such as `ino_t`, `mode_t`, `uid_t`, `gid_t`, `off_t`, and `time_t` to kernel typedefs before including `<asm/stat.h>`, then undefines those aliases.

The rest of the file is compile-time control flow. Architecture gates decide whether `__old_kernel_stat` should be checked and whether `struct stat64` is available on i386. Android gates skip `statfs`, `perf_event`, and vector AIO command checks that are not available there. `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET` compare sanitizer mirror definitions to native Linux kernel header layouts.

## Dependencies
The file depends on `sanitizer_platform.h`, `sanitizer_internal_defs.h`, and `sanitizer_platform_limits_posix.h`. Native dependencies include `<stddef.h>`, `<linux/posix_types.h>`, `<asm/stat.h>` or `<sys/stat.h>` depending on architecture, and `<linux/aio_abi.h>`. Non-Android builds also include `<sys/statfs.h>` and `<linux/perf_event.h>`.

## Integration points
This compilation unit is an ABI validation companion for the broader POSIX platform-limits layer. Interceptors that handle Linux AIO, stat metadata, `perf_event_open` attributes, and kernel-facing buffers rely on the mirror definitions being correct. This file catches mismatches at build time without requiring the conflicting Linux kernel headers in more general sanitizer sources.

## Risks
The main risk is header fragility. Linux kernel headers vary by architecture, kernel header version, libc, and Android versus non-Android environments. The fake typedef block around `<asm/stat.h>` is intentionally delicate because older kernel headers and some PowerPC headers refer to names that userspace headers may not define.

Another risk is incomplete validation on excluded targets. Android and selected architectures skip some checks because the corresponding headers or structs are absent or incompatible. Those exclusions are necessary, but they reduce build-time coverage for those environments.

## Test/build signals
Successful Linux compiler-rt builds validate that sanitizer AIO, stat, and perf-event mirror definitions still match the installed kernel headers for the target architecture. Compile failures from `COMPILER_CHECK` or offset checks indicate ABI drift or incompatible headers. Runtime sanitizer tests involving Linux AIO interceptors, stat-family behavior, and perf-event attribute handling provide downstream behavioral signals.
