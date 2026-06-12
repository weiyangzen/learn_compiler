# Research: sources/linux/fs/exec.c

## Purpose

`exec.c` is the kernel execution transition core for `execve`, `execveat`, and kernel-originated exec. It opens executable files, stages argument and environment strings into a new `linux_binprm` memory context, invokes registered binary-format loaders, commits new credentials, replaces the current `mm_struct`, collapses multithreaded tasks into a single thread, and finalizes process identity, dumpability, signal state, and syscall entry points.

## Important APIs/data structures

- `struct linux_binprm` is the central transient exec object. This file fills `file`, `filename`, `interp`, `argc`, `envc`, `p`, `argmin`, `mm`, `vma`, credentials, interpreter/executable fd state, and point-of-no-return flags.
- `struct linux_binfmt` handlers are registered through `__register_binfmt()` and `unregister_binfmt()` in the global `formats` list guarded by `binfmt_lock`.
- `struct user_arg_ptr` abstracts native and compat user pointers for argv/envp handling.
- Public/exported entry points include `open_exec()`, `copy_string_kernel()`, `setup_arg_pages()`, `transfer_args_to_stack()` for NOMMU, `begin_new_exec()`, `would_dump()`, `setup_new_exec()`, `finalize_exec()`, `remove_arg_zero()`, `kernel_execve()`, `set_binfmt()`, and `set_dumpable()`.
- Syscall entry points are `SYSCALL_DEFINE3(execve)` and `SYSCALL_DEFINE5(execveat)`, plus compat variants under `CONFIG_COMPAT`.

## Control flow

Exec begins in `do_execveat_common()` or `kernel_execve()`, which opens the executable via `alloc_bprm()`/`do_open_execat()`, counts argv/envp, calculates stack limits, copies filename/env/argv strings backward into the nascent stack, and calls `bprm_execve()`. `bprm_execve()` prepares credentials, checks unsafe exec state, runs LSM pre-exec hooks, and delegates to `exec_binprm()`.

`exec_binprm()` repeatedly calls `search_binary_handler()` until a registered binfmt accepts the image or interpreter chaining exceeds the loop limit. A successful binfmt calls back into `begin_new_exec()`, which is the point of no return: it computes final file-derived creds, kills sibling threads through `de_thread()`, cancels io_uring, unshares files, sets the executable file on the new mm, applies dumpability, installs the new mm through `exec_mmap()`, resets timers/signal handlers/thread state, handles close-on-exec, commits credentials, and optionally passes an executable fd to the interpreter.

Architecture/binfmt-specific code later calls `setup_arg_pages()` to finalize stack VMA permissions and placement, `setup_new_exec()` to select mmap layout and release exec locks, and `finalize_exec()` to store the final stack rlimit before `start_thread()`.

## Dependencies

The file depends on VFS open/path helpers, mm and VMA internals, task/signal/credential code, LSM hooks, binfmt modules, audit, ptrace, proc connector, perf, io_uring, rseq, NUMA, sysctl, and architecture hooks from `<asm/mmu_context.h>` and `<asm/tlb.h>`. It includes `internal.h`, `../mm/internal.h`, and optional KUnit coverage via `fs/tests/exec_kunit.c`.

## Integration points

- Binary format modules integrate through the `formats` list and call `begin_new_exec()`/`setup_arg_pages()`/`setup_new_exec()`/`finalize_exec()`.
- VFS integration is through executable opens, `path_noexec()`, write-denial via `exe_file_deny_write_access()`, and `do_close_execat()`.
- Security integration is through `security_bprm_creds_for_exec()`, `security_bprm_check()`, `security_bprm_creds_from_file()`, and credential commit hooks.
- Process-observability integration includes audit, tracepoints, ptrace exec events, proc connector, perf comm/exec notifications, and `/proc/sys/fs/suid_dumpable`.

## Risks

The point-of-no-return split is delicate: after `begin_new_exec()` marks `point_of_no_return`, failures must become fatal rather than returning to the old userspace image. Argument staging has overflow, signal interruption, stack-limit, and user-memory fault risks. Credential handling depends on lock ordering around `cred_guard_mutex`, `exec_update_lock`, `tasklist_lock`, and file-system sharing checks. Interpreter recursion and `AT_EMPTY_PATH`/O_CLOEXEC path construction can make executable paths inaccessible unless the execfd path is handled correctly. Multithreaded exec is especially sensitive because `de_thread()` transfers thread-group leadership and PIDs.

## Test/build signals

This file is built into the core kernel exec path and is gated by configuration branches such as `CONFIG_MMU`, `CONFIG_COMPAT`, `CONFIG_SYSCTL`, and `CONFIG_EXEC_KUNIT_TEST`. The in-file test signal is the optional `#include "tests/exec_kunit.c"`. Runtime signals include exec tracepoints, audit records, ptrace exec events, and warnings such as executable-stack and NULL-argv messages.
