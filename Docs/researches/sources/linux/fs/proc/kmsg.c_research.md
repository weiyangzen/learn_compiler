# Research: sources/linux/fs/proc/kmsg.c

## Purpose
Implements `/proc/kmsg`, the legacy proc interface for reading kernel log records through the syslog backend.

## Important APIs/data structures
`kmsg_open()`, `kmsg_release()`, `kmsg_read()`, and `kmsg_poll()` wrap `do_syslog()` actions. `kmsg_proc_ops` defines a permanent proc entry with read, poll, open, release, and lseek handlers.

## Control flow
Open issues `SYSLOG_ACTION_OPEN`. Reads return `-EAGAIN` for nonblocking readers when no unread data exists; otherwise they call `SYSLOG_ACTION_READ`. Poll waits on `log_wait` and reports readable status when unread data is available. Release closes the syslog proc reader.

## Dependencies
Depends on procfs, poll infrastructure, syslog actions, kernel log waitqueue `log_wait`, and VFS file flags.

## Integration points
Registered at `fs_initcall` as `/proc/kmsg` with root-read permissions. It delegates all log access policy and buffering to the syslog subsystem.

## Risks
The file is a userspace-visible logging ABI. Nonblocking semantics depend on `SYSLOG_ACTION_SIZE_UNREAD`. Multiple readers and syslog permission policy are governed outside this file, so changes in syslog behavior affect `/proc/kmsg` directly.

## Test/build signals
Build requires procfs and syslog support. Runtime checks include open/read/close behavior, nonblocking `-EAGAIN`, poll wakeups after new kernel messages, and expected read permissions for `/proc/kmsg`.
