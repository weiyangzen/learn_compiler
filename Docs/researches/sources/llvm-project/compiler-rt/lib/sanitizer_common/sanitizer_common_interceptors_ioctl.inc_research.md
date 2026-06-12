# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_ioctl.inc

## Purpose
This include file provides common `ioctl` request metadata and pre/post memory annotations for sanitizer interceptors on non-NetBSD platforms.

## Important APIs/data structures
`ioctl_desc` stores a request id, access type (`NONE`, `READ`, `WRITE`, `READWRITE`, `CUSTOM`), argument size, and symbolic name. `ioctl_table_fill` builds a fixed table of known request descriptors using platform `IOCTL_*` constants and sanitizer structure-size constants. `ioctl_init`, `ioctl_lookup`, `ioctl_decode`, `ioctl_common_pre`, and `ioctl_common_post` are the core helpers.

## Control flow
Initialization fills the static table, sorts it by request id, checks for duplicates, and marks it initialized. Lookup first applies Linux-specific request-id fixups for request families that encode subcommands or sizes, then binary-searches the table. If the exact id is not found, it tries stripping the encoded access size for size-parametrized requests. `ioctl_common_pre` marks input buffers as read for `READ` or `READWRITE` descriptors and handles `SIOCGIFCONF` length metadata. `ioctl_common_post` marks output buffers as written for `WRITE` or `READWRITE`, including the returned `ifconf` request array for the custom case.

## Dependencies
The file depends on `sanitizer_flags.h`, sanitizer sorting and checking helpers, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, platform limit constants such as `struct_ifreq_sz`, and ioctl encoding macros such as `IOC_SIZE`, `IOC_DIR`, `IOC_READ`, and `IOC_WRITE`.

## Integration points
The common `ioctl` interceptor includes this file and calls the pre helper before invoking the real syscall/libc function and the post helper after a successful result.

## Risks
The fixed table can become stale as kernels add request ids. The comments note that `READWRITE` and `WRITE` are not fully distinguished. The helper `ioctl_table_lookup` assumes a nonempty table and exact bounds. Custom requests beyond `SIOCGIFCONF` need explicit handling or memory effects may be missed.

## Test/build signals
Signals include successful sanitizer builds on Linux, Solaris, Haiku, iOS, AIX, and glibc variants, plus interceptor tests for terminal, socket, block-device, and variable-sized EVIOC requests. Duplicate request ids intentionally fail initialization through `Die()`.
