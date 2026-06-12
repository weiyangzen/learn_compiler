# Research: sources/linux/tools/testing/selftests/futex/functional/robust_list.c

## Purpose
Tests robust futex list UAPI behavior, including owner death wakeups, size validation, get/set robust list, pending operations, multiple locks, and circular lists.

## Important APIs/Data Structures
Defines `struct lock_struct` with atomic futex and `struct robust_list`, syscall wrappers for `set_robust_list` and `get_robust_list`, clone-based child creation, barriers, and a simplified robust mutex.

## Control Flow
Registers robust lists, creates clone children sharing VM, has children take locks and exit, verifies parent waiters wake with `FUTEX_OWNER_DIED`, validates robust-list length errors, reads robust-list pointers from self/child, tests `list_op_pending`, tests multiple robust elements, and ensures circular lists do not hang kernel exit handling.

## Dependencies
Requires clone, robust futex syscalls, pthread barriers, atomics, mmap stacks, and kselftest harness.

## Integration Points
Built by the functional Makefile but not invoked by the provided `functional/run.sh`.

## Risks
Child management mixes clone, shared VM, and wait/waitpid; races are mitigated with barriers and sleeps but still timing-sensitive.

## Test/Build Signals
Harness pass/fail lines are emitted per robust-list scenario; owner-death failures show missing `FUTEX_OWNER_DIED` or wait timeout/error.
