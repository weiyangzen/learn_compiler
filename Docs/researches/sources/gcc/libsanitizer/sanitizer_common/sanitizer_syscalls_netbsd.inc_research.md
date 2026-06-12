# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscalls_netbsd.inc

## Purpose
This generated include file defines NetBSD-specific syscall prehooks and posthooks for sanitizer interceptors. Its job is not to execute syscalls, but to describe the memory, string, file-descriptor, and fork visibility effects of each syscall so sanitizers can mark data as readable, writable, initialized, acquired, or released at the right time.

## Important APIs/Data Structures
- `PRE_SYSCALL(name)` / `POST_SYSCALL(name)`: generate exported hook functions such as `__sanitizer_syscall_pre_impl_read`.
- `PRE_READ`, `PRE_WRITE`, `POST_READ`, `POST_WRITE`: macro adapters to tool-defined memory hooks like `COMMON_SYSCALL_PRE_READ_RANGE`.
- Optional tool callbacks:
  - `COMMON_SYSCALL_ACQUIRE` / `COMMON_SYSCALL_RELEASE`
  - `COMMON_SYSCALL_FD_CLOSE` / `COMMON_SYSCALL_FD_ACQUIRE` / `COMMON_SYSCALL_FD_RELEASE`
  - `COMMON_SYSCALL_PRE_FORK` / `COMMON_SYSCALL_POST_FORK`
- Large generated hook surface covering classic syscalls, compatibility syscalls, socket APIs, vectored I/O, futexes, time APIs, `*at` variants, ACL operations, and many others.

## Control Flow
- The file first defines no-op defaults for all optional `COMMON_SYSCALL_*` callbacks so tools can include it without implementing every hook.
- Each prehook inspects syscall arguments and marks memory the kernel will read as `PRE_READ` and memory the kernel may write as `PRE_WRITE`.
- Each posthook checks the syscall result and, on success or partial success, converts those preconditions into `POST_READ` or `POST_WRITE` to reflect data that is now known initialized or consumed.
- Representative patterns:
  - `read`, `pread`, `recvfrom`, `readv`: pre-mark output buffers writable, post-mark only the bytes actually produced.
  - `write`, `pwrite`, `sendto`, `writev`: pre-mark input buffers readable and post-confirm those reads on success.
  - Path-based syscalls such as `open`, `unlink`, `rename`, and `mkdirat`: pre-read NUL-terminated path strings and post-read them on success.
  - `fork`: delegates to `COMMON_SYSCALL_PRE_FORK` and `COMMON_SYSCALL_POST_FORK`.
  - `close`: delegates to `COMMON_SYSCALL_FD_CLOSE`.
- The file also contains many explicit `/* TODO */` bodies, showing incomplete modeling coverage for more complex or legacy syscalls.

## Dependencies
- Generated from NetBSD syscall metadata and guarded by `SANITIZER_NETBSD`.
- Requires the including interceptor translation unit to define the `COMMON_SYSCALL_*` macros appropriate for the specific sanitizer.
- Uses NetBSD sanitizer compatibility structs such as `__sanitizer_msghdr`, `__sanitizer_iovec`, ptrace structures, and size constants supplied elsewhere in the runtime.

## Integration Points
- Included directly into tool-specific interceptor files for AddressSanitizer, ThreadSanitizer, MemorySanitizer, and related runtimes on NetBSD.
- Bridges low-level syscall semantics to each tool’s shadow-memory or happens-before instrumentation through the `COMMON_SYSCALL_*` macro layer.
- Because it exports `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` symbols, external dispatch code can call into it generically by syscall name.

## Risks
- The file is generated and very large, so manual edits would be brittle; the header explicitly says `DO NOT EDIT`.
- Coverage is uneven: many hooks are precise, but many others remain `TODO`, which can leave sanitizer state incomplete for less common syscalls.
- Hook correctness depends on exact argument interpretation, especially for variable-sized buffers, compatibility syscalls, and complex structures like `ptrace` requests.
- As a generated snapshot from 2020 NetBSD syscall metadata, it may lag newer kernel interfaces unless regenerated.

## Test/Build Signals
- The file advertises its generator (`generate_netbsd_syscalls.awk`) and source metadata, which is the main provenance signal.
- Successful integration depends on tool-specific builds defining the expected `COMMON_SYSCALL_*` macros.
- Runtime confidence comes from interceptor tests covering representative syscalls, especially read/write, socket, vectored I/O, and process-management paths.
