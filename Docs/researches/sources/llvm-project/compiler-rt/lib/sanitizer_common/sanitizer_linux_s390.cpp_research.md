# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_linux_s390.cpp

## Purpose
`sanitizer_linux_s390.cpp` supplies Linux s390/s390x-specific implementations that are too ABI-specific for the generic Linux platform file. It implements `internal_mmap`, `internal_clone`, and a s390x kernel safety check for CVE-2016-2143.

## Important APIs/Data Structures
- `internal_mmap` packages arguments in an `s390_mmap_params` struct and calls `__NR_mmap` on s390x or `__NR_mmap2` with page-unit offsets on 31-bit s390.
- `internal_clone` builds an s390 stack frame, passes clone arguments in registers `r2` through `r6`, invokes `svc __NR_clone`, calls the child function in the child path, and exits via `__NR_exit`.
- `FixedCVE_2016_2143` parses `uname.release` and distro suffixes to decide whether the running s390x kernel is safe.
- `AvoidCVE_2016_2143` reports and aborts unless the kernel is known safe or `SANITIZER_IGNORE_CVE_2016_2143` is set.

## Control Flow
Compilation is gated by `SANITIZER_LINUX && SANITIZER_S390`. The mmap wrapper chooses syscall number and offset representation by `__s390x__`. The clone wrapper validates function and stack, aligns the child frame, emits inline assembly, and maps kernel negative errno returns to `errno` plus `-1`. The CVE check parses major, minor, and optional patch versions, then applies known fixed thresholds for upstream, RHEL6/RHEL7, and Ubuntu kernels.

## Dependencies
The file depends on Linux s390 syscall ABI, `<sys/syscall.h>`, `unistd.h`, `errno`, `sys/utsname.h`, `sanitizer_libc.h`, and `sanitizer_linux.h`. It calls `internal_uname`, `GetEnv`, `Report`, and `Die`.

## Integration Points
The generic Linux platform layer declares `internal_clone` for s390 and excludes generic `internal_mmap` for `SANITIZER_S390`, so this file provides the required definitions. Initialization code on s390x can call `AvoidCVE_2016_2143` before sanitizers reserve high virtual addresses and later fork helper processes.

## Risks
Inline assembly and stack-frame layout must match s390 ABI exactly. Version parsing is conservative, so unrecognized patched vendor kernels may abort unless overridden. Conversely, an incorrect allow-list threshold would expose users to a host-kernel crash. The 31-bit mmap offset path assumes page alignment through the caller contract.

## Test/Build Signals
Build signals are s390 and s390x Linux compiler-rt builds that assemble `internal_clone`. Runtime signals include mmap offset tests, clone child execution tests, sanitizer startup on known fixed and known vulnerable kernel version strings, and override behavior with `SANITIZER_IGNORE_CVE_2016_2143`.
