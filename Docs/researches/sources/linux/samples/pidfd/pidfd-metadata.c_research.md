# Research: sources/linux/samples/pidfd/pidfd-metadata.c

## Purpose

Userspace sample showing how to pair a pidfd with `/proc/<pid>` metadata access to avoid PID reuse races.

## Important APIs and Data Structures

Uses `clone()`/`__clone2()` with `CLONE_PIDFD`, raw `pidfd_send_signal` syscall wrapper, `open()` on `/proc/<pid>`, `openat()` for `status`, `read()`, `write()`, and `wait()`.

## Control Flow

Main clones a child and receives a pidfd, opens `/proc/<pid>` as a directory, verifies the process still matches by sending signal 0 through the pidfd, closes the pidfd, opens `status` relative to the procfd, copies it to stdout, waits for the child, and exits.

## Dependencies

Depends on clone pidfd support, pidfd_send_signal syscall number, procfs, libc clone wrappers, and architecture stack handling.

## Integration Points

Built by the pidfd sample Makefile; demonstrates a pattern for metadata lookup protected by pidfd liveness checks.

## Risks

The child exits immediately, so verification may race and fail depending on timing; fallback `__NR_pidfd_send_signal=-1` produces syscall failure on old headers; stack is a fixed local array.

## Test and Build Signals

Build with userspace headers. Runtime signal is child PID and `/proc/<pid>/status` content printed, or clear warning if CLONE_PIDFD/syscall support is missing.
