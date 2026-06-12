# Research: sources/linux/tools/testing/selftests/namespaces/wrappers.h

## Purpose
This header provides a local syscall wrapper for `listns()` so namespace selftests can call the syscall even when libc does not expose it yet. It centralizes architecture-specific syscall numbers and the inline call signature.

## Important APIs/Data Structures
The header includes `<linux/nsfs.h>` for `struct ns_id_req`, `<linux/types.h>` for `__u64`, and `<sys/syscall.h>`/`<unistd.h>` for `syscall()`. It defines `__NR_listns` when missing, with special numbers for alpha and MIPS ABI variants and a default value of 470. The exported helper is `static inline int sys_listns(const struct ns_id_req *req, __u64 *ns_ids, size_t nr_ns_ids, unsigned int flags)`.

## Control Flow
At compile time, the preprocessor checks whether `__NR_listns` is already defined. If not, it chooses an architecture-specific fallback. At runtime, `sys_listns()` forwards the request pointer, output buffer, count, and flags directly to `syscall(__NR_listns, ...)`.

## Dependencies
All callers depend on kernel headers that define `struct ns_id_req` and related constants such as `LISTNS_CURRENT_USER`. The runtime kernel must implement the syscall number used by the build target; otherwise tests generally see `ENOSYS` and skip.

## Integration Points
This header is included by most namespace selftests in this group. It is the single integration point between test code and the raw `listns()` syscall ABI.

## Risks
Hard-coded syscall numbers can become stale or be wrong for architectures not covered by the conditional logic. The wrapper returns `int` even though callers often store the result in `ssize_t`; large return counts would be truncated, though the tests use small buffers. Since this is an inline wrapper, any ABI mismatch affects every including test binary.

## Test/Build Signals
Compile success indicates `struct ns_id_req` and type definitions are available. Runtime `ENOSYS` across all `listns()` tests indicates the kernel lacks syscall support or the fallback syscall number is incorrect for the architecture.
