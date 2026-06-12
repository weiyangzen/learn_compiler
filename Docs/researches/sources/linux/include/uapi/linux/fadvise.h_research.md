# Research: sources/linux/include/uapi/linux/fadvise.h

## Purpose
This header defines numeric advice values for `posix_fadvise`-style file access pattern hints.

## Important APIs/Data Structures
The constants are `POSIX_FADV_NORMAL`, `POSIX_FADV_RANDOM`, `POSIX_FADV_SEQUENTIAL`, `POSIX_FADV_WILLNEED`, `POSIX_FADV_DONTNEED`, and `POSIX_FADV_NOREUSE`. `DONTNEED` and `NOREUSE` have different numeric values on `__s390x__` than on other architectures.

## Control Flow
There is no executable control flow. The compile-time architecture branch selects the ABI numbers that userspace passes to the kernel.

## Dependencies
The file is self-contained and does not include other headers.

## Integration Points
It is used by libc wrappers, file copy tools, databases, media scanners, and any program that hints expected cache behavior for file ranges.

## Risks
The s390x conditional is the main ABI hazard. Hard-coding generic numeric values in cross-platform code can issue the wrong advice on s390x. Because these are hints, functional failures may appear as performance regressions rather than obvious errors.

## Test/Build Signals
Build tests should compile on generic and s390x targets. Runtime tests can verify accepted advice values through `posix_fadvise` or syscall wrappers, though performance behavior is workload- and filesystem-dependent.
