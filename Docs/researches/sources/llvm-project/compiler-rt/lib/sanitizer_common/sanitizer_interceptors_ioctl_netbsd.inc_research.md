# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_interceptors_ioctl_netbsd.inc

## Purpose
`sanitizer_interceptors_ioctl_netbsd.inc` describes NetBSD ioctl request memory effects for common sanitizer interceptors. It lets interceptors mark user buffers as read before a syscall and written after a successful syscall.

## Important APIs/Data Structures
`ioctl_desc` stores request id, transfer type (`NONE`, `READ`, `WRITE`, `READWRITE`, `CUSTOM`), argument size, and name. `ioctl_table` is a fixed table populated by `ioctl_table_fill` from many NetBSD ioctl constants and sanitizer platform-limit size symbols. Lookup and handling helpers include `ioctl_init`, `ioctl_table_lookup`, `ioctl_decode`, `ioctl_lookup`, `ioctl_common_pre`, and `ioctl_common_post`.

## Control Flow
On initialization, the table is filled, sorted, checked for duplicate or unsorted request ids, and marked initialized. Lookup first binary-searches the explicit table, then retries with the encoded access-size bits stripped. Unknown requests can be decoded from ioctl direction and size bits. Pre-handling marks input buffers with `COMMON_INTERCEPTOR_READ_RANGE`; post-handling marks output buffers with `COMMON_INTERCEPTOR_WRITE_RANGE`.

## Dependencies
The file is guarded by `SANITIZER_NETBSD` and includes `sanitizer_flags.h`. It expects many `IOCTL_*`, `struct_*_sz`, `IOC_*`, `COMMON_INTERCEPTOR_*`, `Sort`, `Printf`, `Die`, and sanitizer platform-limit declarations from the including interceptor translation unit.

## Integration Points
The common ioctl interceptor includes this file for NetBSD-specific request metadata. It integrates with sanitizer memory access instrumentation by describing the kernel's read/write contract for ioctl arguments.

## Risks
The table must track NetBSD headers and ABI structure sizes. Direction naming is from the kernel perspective and is easy to invert; the code maps `IOC_READ` to sanitizer `WRITE` during decode because the kernel writes to user memory. The binary search has a boundary-sensitive access when `ioctl_table_size` is zero, although normal initialization fills the table.

## Test/Build Signals
NetBSD builds validate request constants and structure-size symbols. Interceptor tests should cover known table requests, size-stripped requests, decoded unknown requests, `SIOCGIFCONF` custom behavior, duplicate table detection, and read/write range annotations.
