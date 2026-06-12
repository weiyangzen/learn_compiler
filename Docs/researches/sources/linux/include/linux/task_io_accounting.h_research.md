# Research: sources/linux/include/linux/task_io_accounting.h

## Purpose
Declares the per-task I/O accounting payload embedded through scheduler task state to track character and block I/O statistics.

## Important APIs/Data Structures
`struct task_io_accounting` conditionally includes `rchar`, `wchar`, `syscr`, and `syscw` when `CONFIG_TASK_XACCT` is enabled, plus `read_bytes`, `write_bytes`, and `cancelled_write_bytes` when `CONFIG_TASK_IO_ACCOUNTING` is enabled.

## Control Flow
This header only defines storage. Writers in accounting helper headers and I/O paths increment fields on the current task; aggregation code later folds per-task fields into process or reporting structures.

## Dependencies
It assumes fixed-width kernel integer types are available from the including scheduler headers. The file is designed to be included via `sched.h`, not directly.

## Integration Points
Taskstats, proc reporting, resource accounting, filesystem I/O paths, and block I/O accounting helpers consume this structure.

## Risks
Fields disappear under configuration options, so direct users must be guarded by the same `CONFIG_*` checks or use helper APIs. `cancelled_write_bytes` is intentionally separate to avoid losing information when dirty page-cache writes are truncated before disk I/O.

## Test/Build Signals
Compile permutations should cover task extended accounting only, block I/O accounting only, both, and neither. Runtime signals include correct `/proc` or taskstats byte and syscall counters during reads, writes, and cancelled dirty writes.
