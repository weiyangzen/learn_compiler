# Research: sources/linux/kernel/acct.c

## Purpose

`acct.c` implements BSD process accounting. It lets privileged users enable accounting to a regular file, collects process resource data at exit, encodes it into the configured `acct_t` format, and writes records while handling namespace lifetime, filesystem unmounts, free-space suspension, and safe file shutdown.

## Important APIs and Data Structures

- `struct bsd_acct_struct` stores the accounting file, namespace, fs pin, refcount, mutex, active/check-space state, work item, completion, and cached `acct_t` record.
- `SYSCALL_DEFINE1(acct)` enables or disables accounting and requires `CAP_SYS_PACCT`.
- `acct_on()` opens and validates the target file, creates an internal mount/file reference, initializes accounting state, inserts an fs pin, and swaps it into `pid_namespace->bacct`.
- `acct_collect()` accumulates per-process CPU time, faults, memory, exit code, and flags into `current->signal->pacct`.
- `acct_process()` writes accounting records for the active pid namespace and its parents.
- `acct_exit_ns()` shuts accounting down for a pid namespace.
- Encoding helpers include `encode_comp_t()`, `encode_comp2_t()`, and `encode_float()` depending on `ACCT_VERSION`.

## Control Flow

Enabling accounting opens the user path with append/write flags, clones an internal mount, validates that it is a writable regular file outside internal/proc/sysfs-style filesystems, allocates `bsd_acct_struct`, pins the mount, and atomically replaces any previous namespace accounting pin. Disabling accounting kills the namespace pin.

On process exit, `acct_collect()` records resource data under `sighand->siglock`, including virtual memory size for the final thread group exit. `acct_process()` looks upward through pid namespaces for active accounting and then calls `slow_acct_process()`. Each namespace accounting object is acquired with RCU/refcount validation, locked, filled via `fill_ac()`, and written by `acct_write_process()`. Writes use the credentials of the opener, bypass file-size resource limits temporarily, and are skipped if free-space thresholds suspend accounting or filesystem freeze protection cannot be acquired.

When the filesystem pin is killed, `acct_pin_kill()` fills one final record, schedules `close_work()`, waits for completion, clears the namespace accounting pointer, removes the pin, and drops the final reference.

## Dependencies

This file depends on VFS file opening/writing/statfs APIs, fs pins, pid namespaces, credentials/capabilities, task accounting state, signal locks, tty data, jiffies/HZ, sysctl registration, RCU/refcounting, workqueues, and ACCT ABI definitions.

## Integration Points

The syscall is exposed as `acct(2)`. Namespace code calls `acct_exit_ns()`. Process exit code calls `acct_collect()` and `acct_process()`. `CONFIG_SYSCTL` exposes `/proc/sys/kernel/acct` parameters controlling resume/suspend thresholds and check interval. The kernel `Makefile` includes this file under `CONFIG_BSD_PROCESS_ACCT`.

## Risks

The code has sensitive lifetime interactions between namespace accounting pointers, fs pins, internal files, and workqueue-based close. Free-space checks are intentionally periodic and can skip writes when filesystems are frozen. The accounting file validation rejects unsafe filesystem targets, so weakening those checks could allow recursion or internal filesystem writes. Temporarily raising `RLIMIT_FSIZE` must be restored reliably after writes.

## Test and Build Signals

Build signal is `CONFIG_BSD_PROCESS_ACCT`. Runtime signals include successful `acct()` enable/disable, records written on process exit, accounting pause/resume messages at configured free-space thresholds, safe behavior on unmount/remount read-only, correct namespace inheritance, and sysctl visibility when enabled.
