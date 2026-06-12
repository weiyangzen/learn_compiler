# Research: sources/llvm-project/compiler-rt/include/sanitizer/linux_syscall_hooks.h

## Purpose

This header defines the public sanitizer Linux syscall hook surface. It gives direct syscall users a pair of pre- and post-call hooks for many Linux syscalls so the active sanitizer runtime can inspect arguments, update shadow state, observe memory effects, and handle syscall-specific behavior around the raw kernel transition.

## Important APIs/Data Structures

- Public wrapper macros follow the form `__sanitizer_syscall_pre_<name>(...)` and `__sanitizer_syscall_post_<name>(res, ...)`.
- The wrappers cast syscall arguments to `long` and forward to implementation declarations named `__sanitizer_syscall_pre_impl_<name>` and `__sanitizer_syscall_post_impl_<name>`.
- The file declares hundreds of implementation hook functions using `long` arguments, with post hooks taking the syscall result as the first parameter.
- Covered syscall families include time and timers, process and identity management, scheduling, signals, filesystem metadata, extended attributes, memory mapping and protection, file descriptor I/O, directory and path operations, sockets and networking, polling/epoll/select, resource limits, SysV IPC, POSIX message queues, key management, NUMA/memory policy, inotify/fanotify, splice/vmsplice/tee, namespace/process VM operations, fork/vfork, signal action, alternate stacks, and futex.
- There are no structs or typedefs in this header; its data model is the normalized `long` syscall ABI plus macro parameters.

## Control Flow

The header comment documents the intended sequence:

1. Call `__sanitizer_syscall_pre_<syscall>(...args...)`.
2. Execute the raw `syscall(__NR_<syscall>, ...args...)`.
3. Call `__sanitizer_syscall_post_<syscall>(res, ...args...)` with the syscall result and original arguments.

The public macros are the typed-looking entry points callers use. They normalize all pointer, integer, flag, and size arguments to `long`, then call the underlying `*_impl_*` symbol implemented by the sanitizer runtime. The header itself has no branching logic beyond macro expansion and C++ linkage wrapping.

## Dependencies

The file has no standard-library includes. It is self-contained at the declaration level and wraps implementation declarations in `extern "C"` for C++ consumers. The declarations assume Linux syscall naming and `long`-sized syscall argument passing.

## Integration Points

This header integrates direct syscall sites with sanitizer runtimes. Code that bypasses libc interceptors can still notify sanitizers by bracketing syscalls with the pre/post macros. Runtime implementations elsewhere in compiler-rt provide the `__sanitizer_syscall_*_impl_*` functions that understand which pointer arguments may be read or written by each syscall and how to update sanitizer metadata after success or failure.

It also complements the libc interceptor hooks in `common_interface_defs.h`: libc calls may be observed through interceptors, while raw syscalls can be observed through this explicit hook API.

## Risks

- The macro layer can evaluate arguments when forwarding them. Callers should avoid expressions with side effects as syscall hook arguments.
- Argument normalization to `long` is ABI-sensitive. It fits Linux syscall conventions but still depends on platform pointer and integer widths.
- Pre and post hooks must be paired with the same syscall arguments. Passing modified arguments to the post hook can corrupt sanitizer state.
- Post hooks receive the raw result and must interpret success/failure correctly in the runtime implementation.
- Coverage is broad but finite; a syscall absent from this header will not have a matching public hook macro.
- Because this is a generated-style API surface, manual edits risk introducing mismatches between macro names, implementation declaration names, and argument order.

## Test/Build Signals

- The include guard is `SANITIZER_LINUX_SYSCALL_HOOKS_H`.
- C and C++ compile tests should include the header and expand representative pre/post macros for zero-argument, pointer-argument, and six-argument syscalls.
- Link tests require sanitizer runtime definitions for the selected `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` symbols.
- Runtime tests should bracket raw syscalls that write user memory, such as time, stat, read, recv, getcwd, and futex-related calls, then verify sanitizer shadow state and error behavior.
- Regeneration or audit tests should check macro-to-implementation argument order, result placement in post hooks, and C linkage for implementation declarations.
