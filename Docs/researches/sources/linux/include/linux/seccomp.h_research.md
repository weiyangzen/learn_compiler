# Research: sources/linux/include/linux/seccomp.h

## Purpose
This header exposes kernel entry points and configuration-gated helpers for seccomp enforcement, prctl integration, filter lifetime management, checkpoint/restore filter export, and optional seccomp cache debugging.

## Important APIs/Data Structures
`SECCOMP_FILTER_FLAG_MASK` defines the accepted filter-installation flags. `SECCOMP_NOTIFY_ADDFD_SIZE_VER0` and `SECCOMP_NOTIFY_ADDFD_SIZE_LATEST` track the published notification addfd structure size. Important functions include `secure_computing()`, `__secure_computing()`, `secure_computing_strict()`, `prctl_get_seccomp()`, `prctl_set_seccomp()`, `seccomp_mode()`, `seccomp_filter_release()`, `get_seccomp_filter()`, `seccomp_get_filter()`, `seccomp_get_metadata()`, and optionally `proc_pid_seccomp_cache()`.

## Control Flow
On syscall entry, `secure_computing()` checks syscall work state and calls `__secure_computing()` only when seccomp work is pending. Strict-mode architectures without filter support use `secure_computing_strict()`. Process-control paths use `prctl_get_seccomp()` and `prctl_set_seccomp()` to query or install policy. Task lifetime code calls filter get/release helpers, and checkpoint/restore may export filters and metadata when both relevant configs are enabled.

## Dependencies
The header includes `uapi/linux/seccomp.h` and `linux/seccomp_types.h`. Under `CONFIG_SECCOMP`, it also includes `linux/thread_info.h`, `linux/atomic.h`, and `asm/seccomp.h`. Most behavior is gated by `CONFIG_SECCOMP`, `CONFIG_HAVE_ARCH_SECCOMP_FILTER`, `CONFIG_SECCOMP_FILTER`, `CONFIG_CHECKPOINT_RESTORE`, and `CONFIG_SECCOMP_CACHE_DEBUG`.

## Integration Points
It integrates syscall-entry code, prctl handling, BPF seccomp filters, task lifecycle management, checkpoint/restore, `/proc` debug reporting, and architecture-specific seccomp support.

## Risks
Seccomp enforcement sits on the syscall-entry path, so stubs and real functions must preserve fast-path behavior. Feature-gated stubs return `0`, `-EINVAL`, or no-op depending on semantic context; callers must not treat all stubs as success. Filter pointer lifetime is security-sensitive and coordinated with `struct seccomp` in `seccomp_types.h`.

## Test/Build Signals
Build signals include successful compilation across `CONFIG_SECCOMP` and `CONFIG_SECCOMP_FILTER` combinations. Runtime signals include correct syscall denial/allowance, prctl error codes, filter refcounting under fork/exit, and checkpoint/restore filter dump behavior when enabled.
