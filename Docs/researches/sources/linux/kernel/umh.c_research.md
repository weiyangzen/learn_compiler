# Research: sources/linux/kernel/umh.c

## Purpose

`umh.c` implements kernel usermode helper execution. It prepares helper subprocess metadata, starts user-space programs from kernel context, handles wait modes, supports system suspend/freezer disabling, and exposes sysctls limiting helper capabilities.

## Important APIs/Data Structures

- `call_usermodehelper_setup()`, `call_usermodehelper_exec()`, and `call_usermodehelper()` are the public helper APIs.
- `call_usermodehelper_exec_async()`, `_sync()`, and `_work()` perform the worker-thread execution paths.
- `usermodehelper_read_trylock()`, `usermodehelper_read_lock_wait()`, `usermodehelper_read_unlock()`, `__usermodehelper_set_disable_depth()`, and `__usermodehelper_disable()` coordinate disabling.
- Global capability masks `usermodehelper_bset` and `usermodehelper_inheritable` are exposed through sysctls.

## Control Flow

Callers allocate `subprocess_info`, fill path/argv/envp and optional init/cleanup callbacks, then call `call_usermodehelper_exec()`. The exec path checks disabled state, handles static-helper no-op behavior, sets up completion for waiting callers, and queues work to `system_unbound_wq`.

The worker either creates a synchronous user-mode thread and waits for its exit status or starts an auto-reaped helper. The async child resets signal handlers, umask, priority, prepares kernel credentials constrained by the sysctl capability masks, runs the optional init callback, waits for initramfs, and calls `kernel_execve()`. Completion/freeing is coordinated through `umh_complete()` and `sub_info->complete`.

## Dependencies

The file depends on workqueues, user-mode thread creation, credentials/capabilities, completions, wait queues, freezer support, initramfs synchronization, sysctl, security and mount headers, and module trace events.

## Integration Points

Kernel subsystems use this file to invoke `/sbin/modprobe`-style helpers or configured static helpers. Suspend/hibernation paths disable helpers through the exported lock/disable APIs. Sysctl registration under `kernel/usermodehelper` lets administrators reduce helper capabilities.

## Risks

Lifetime handling differs across `UMH_NO_WAIT`, killable waits, and process waits; completion ownership must be exact to avoid leaks or use-after-free. Disabling races are managed by `running_helpers` and `umhelper_sem`. Empty static helper paths intentionally turn calls into successful no-ops, which callers must not mistake for execution.

## Test/Build Signals

Build with and without `CONFIG_SYSCTL` and `CONFIG_STATIC_USERMODEHELPER`. Runtime checks include `UMH_NO_WAIT`, `UMH_WAIT_EXEC`, `UMH_WAIT_PROC`, `UMH_KILLABLE`, disabled-helper returns, capability sysctl reads/writes, and helper execution during initramfs or freezer transitions.
