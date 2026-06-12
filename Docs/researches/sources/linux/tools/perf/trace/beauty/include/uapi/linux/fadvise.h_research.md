# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/fadvise.h

## Purpose

`fadvise.h` defines the small userspace ABI value set used by `posix_fadvise()`-style file access hints. In this perf trace beauty copy, the constants give decoders stable names for numeric advice arguments without including the full kernel UAPI tree.

## Important APIs and Data Structures

- `POSIX_FADV_NORMAL`, `POSIX_FADV_RANDOM`, `POSIX_FADV_SEQUENTIAL`, and `POSIX_FADV_WILLNEED` describe normal, random, sequential, and prefetch-oriented access patterns.
- `POSIX_FADV_DONTNEED` tells the kernel the caller no longer needs cached pages in the advised range.
- `POSIX_FADV_NOREUSE` marks data as likely accessed once.
- There are no structs or functions; this header is an ABI constant map.

## Control Flow

The control flow is entirely external: userspace passes one of these values to the fadvise syscall path, the kernel maps it to page-cache or readahead behavior, and perf trace can render the integer argument as a symbolic name. The only compile-time branch is for `__s390x__`, where `DONTNEED` and `NOREUSE` intentionally use different numeric values than other architectures.

## Dependencies

The header has no includes. Its only dependency is the compiler predefine `__s390x__`, which selects the architecture-specific ABI values.

## Integration Points

Perf trace beauty tables can include this file to decode advice arguments. User programs and libc headers must agree with the same numeric values, especially on s390-64 where the ABI diverges from the common values.

## Risks

The key risk is treating `POSIX_FADV_DONTNEED` and `POSIX_FADV_NOREUSE` as universal numeric constants; doing so would misdecode or miscompile s390-64 behavior. Since the file is short and ABI-facing, renumbering any constant would be a userspace compatibility break.

## Test and Build Signals

Build signals are successful preprocessing for both generic and `__s390x__` targets. Runtime/test signals are perf trace showing the expected symbolic advice names for fadvise calls and architecture-specific tests confirming that s390-64 reports `DONTNEED=6` and `NOREUSE=7` while other builds use `4` and `5`.
