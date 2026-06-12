# Research: sources/linux/include/linux/task_io_accounting_ops.h

## Purpose
Provides inline operations for updating, initializing, and aggregating `struct task_io_accounting` fields.

## Important APIs/Data Structures
The header exposes `task_io_account_read()`, `task_io_account_write()`, `task_io_account_cancelled_write()`, `task_io_get_inblock()`, `task_io_get_oublock()`, `task_io_accounting_init()`, `task_blk_io_accounting_add()`, `task_chr_io_accounting_add()`, and `task_io_accounting_add()`.

## Control Flow
I/O paths call the read/write/cancel helpers on `current->ioac`. Aggregation first adds character accounting if enabled, then block accounting if enabled. Inblock and oublock helpers approximate 512-byte block counts by shifting byte counters.

## Dependencies
The header includes `linux/sched.h` for `current`, `task_struct`, and embedded accounting fields. It relies on configuration symbols `CONFIG_TASK_IO_ACCOUNTING` and `CONFIG_TASK_XACCT`.

## Integration Points
Filesystem, block, proc, and taskstats code use these helpers rather than touching conditional fields directly.

## Risks
Disabled configurations silently compile helpers to no-ops or zero returns, which can make missing accounting look like a valid zero. Byte-to-block conversion is approximate and fixed at 512-byte units.

## Test/Build Signals
Build all accounting configuration combinations. Runtime tests should verify current-task increments, aggregation into destination structures, 512-byte block conversion, and zero/no-op behavior when accounting is disabled.
