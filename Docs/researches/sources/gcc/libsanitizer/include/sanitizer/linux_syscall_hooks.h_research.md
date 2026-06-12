# Research: sources/gcc/libsanitizer/include/sanitizer/linux_syscall_hooks.h

## Purpose
This header exposes the Linux syscall hook surface used by sanitizer runtimes. It documents and standardizes the pattern of invoking a sanitizer-specific pre-hook before a raw syscall and a post-hook after the syscall result is available. Its role is ABI-facing rather than algorithmic: it gives interceptors and wrappers a stable set of names for forwarding syscall arguments into the active sanitizer runtime.

## Important APIs/Data Structures
The dominant API surface is a large family of macros named `__sanitizer_syscall_pre_<name>(...)` and `__sanitizer_syscall_post_<name>(res, ...)`. Each macro converts its arguments to `long` and forwards them to a matching implementation symbol such as `__sanitizer_syscall_pre_impl_time(long tloc)` or `__sanitizer_syscall_post_impl_futex(long res, long uaddr, long futex_op, long val, long timeout, long uaddr2, long val3)`.

There are no structs, enums, or inline helper classes in this header. The effective data model is the syscall ABI itself: arguments are normalized to `long`, and post-hooks consistently receive the syscall return value as their first parameter. The file therefore acts like a generated dispatch table encoded as C macros plus a tail block of `extern "C"` function prototypes.

## Control Flow
The intended control flow is explicitly described in the file header:
1. Call `__sanitizer_syscall_pre_<syscall>(args...)`.
2. Execute the real `syscall(__NR_<syscall>, ...)`.
3. Call `__sanitizer_syscall_post_<syscall>(res, args...)`.

Within the header, control flow is shallow. A wrapper macro performs only argument casting and direct forwarding to the corresponding `_impl_` function. There is no branching logic, no local state, and no fallback path in the header itself. All behavioral decisions are deferred to the runtime implementation of the declared `_impl_` functions.

## Dependencies
This file is intentionally self-contained and does not include other sanitizer headers. Its main dependencies are the C/C++ compiler, Linux syscall naming conventions, and runtime objects that define every declared `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` symbol. The `extern "C"` block signals C linkage compatibility for C++ consumers.

## Integration Points
Integration happens at syscall interception boundaries. Any sanitizer-aware wrapper around kernel syscalls can include this header and mechanically bracket a syscall with the matching pre/post macros. The interface spans a very broad syscall set, including time APIs, scheduling, signals, process control, timerfd/signalfd, module loading, namespace APIs, and memory-related calls such as `mmap` and `futex`.

The two-layer design matters for integration:
- Callers use the macro layer, which preserves syscall-shaped names and handles `long` casting.
- Sanitizer runtimes implement the `_impl_` layer, where actual memory checking, shadow updates, pointer validation, or bookkeeping can occur.

## Risks
The main risk is ABI drift. Because the header hardcodes a vast list of syscall wrappers and matching prototypes, any mismatch between macro signatures, prototype signatures, and runtime implementations can break interception or silently corrupt argument interpretation.

The blanket cast to `long` is pragmatic for Linux syscall conventions but carries portability and maintainability risk if a caller assumes richer typing. The header also has scale risk: with more than three thousand lines and hundreds of syscall pairs, manual edits are error-prone, suggesting it is likely generated or maintained mechanically.

Another risk is incomplete coverage. If a caller invokes a syscall without the matching pre/post hooks, sanitizer visibility becomes inconsistent, which can create blind spots around pointer-output syscalls or synchronization primitives.

## Test/Build Signals
This file is a public interface header with include guards and no implementation logic, so compile-time success mainly depends on declaration consistency and downstream symbol definitions. Useful build signals are:
- C and C++ compilation should both succeed because the prototypes are wrapped in `extern "C"` when appropriate.
- Any sanitizer runtime linked against users of this header must provide the referenced `_impl_` symbols.
- The file’s repetitive macro-to-prototype mapping makes interface-generation checks or symbol audits more valuable than unit tests inside the header itself.

There are no embedded tests, assertions, or feature probes in the file. The strongest quality signal is whether interceptor code and runtime objects build and link cleanly against this header across supported Linux targets.
