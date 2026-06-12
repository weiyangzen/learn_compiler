# Research: sources/linux/include/uapi/asm-generic/socket.h

## Purpose
This header defines generic `SOL_SOCKET` socket option numbers and socket-control-message aliases. It is the user/kernel ABI for `setsockopt()`, `getsockopt()`, and ancillary data at socket level for architectures using generic socket constants.

## Important APIs and Data Structures
The primary constants are `SOL_SOCKET` and `SO_*` option numbers, including core options like `SO_REUSEADDR`, `SO_TYPE`, `SO_ERROR`, buffer sizing, credentials/security options, BPF/filter attachment, timestamping, busy-polling, pacing, zerocopy, namespace cookies, pidfd passing, device-memory receive hints, receive priority, and `SO_INQ`.

The header defines old and new time-related option numbers: `SO_TIMESTAMP_OLD`, `SO_TIMESTAMPNS_OLD`, `SO_TIMESTAMPING_OLD`, `SO_RCVTIMEO_OLD`, `SO_SNDTIMEO_OLD`, and their `_NEW` variants. User-visible aliases such as `SO_TIMESTAMP`, `SO_RCVTIMEO`, and `SCM_TIMESTAMPING` select old or new numbers based on word size and `time_t` size.

## Control Flow
The logic is preprocessor-only. PowerPC-compatible overrides can predefine the credential/time low-number options. For non-kernel users, timestamp and timeout aliases are chosen with compile-time conditions: 64-bit and x32 use the old numbers directly, while other userspace builds choose based on `sizeof(time_t)` versus `sizeof(__kernel_long_t)`.

## Dependencies
The header includes `linux/posix_types.h` and `asm/sockios.h`. It relies on type-size macros such as `__BITS_PER_LONG`, `__kernel_long_t`, and userspace `time_t`.

## Integration Points
These constants are consumed by libc socket APIs, network daemons, BPF loaders, timestamping users, `sendmsg()`/`recvmsg()` ancillary data, and kernel socket option dispatch. Driver and protocol code interpret the values after `SOL_SOCKET` dispatch.

## Risks
Option numbers are ABI and cannot be renumbered. Time64 transition aliases are a common compatibility risk: wrong selection can make 32-bit userspace pass timeval/timespec layouts that the kernel interprets incorrectly. Some options have privilege requirements or hardware/protocol dependencies, so applications must handle `ENOPROTOOPT`, `EPERM`, and kernel-version variation.

## Test and Build Signals
Signals include UAPI header compilation on 32-bit, 64-bit, and x32 targets; socket selftests for timestamping, credentials, BPF filters, busy poll, zerocopy, pidfds, and device memory; plus libc tests that validate `SO_*` alias values for time32/time64 builds.
