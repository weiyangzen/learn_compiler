# Research: sources/linux/fs/dlm/recoverd.c

## Purpose
This file implements the per-lockspace DLM recovery kernel thread and the top-level recovery orchestration sequence.

## Important APIs/Data Structures
Public APIs are `dlm_recoverd_start()`, `dlm_recoverd_stop()`, `dlm_recoverd_suspend()`, and `dlm_recoverd_resume()`. Internal helpers create/release snapshots of active root resources and current master resources, execute `ls_recover()`, and re-enable locking. It coordinates flags such as `LSFL_RECOVER_WORK`, `LSFL_RECOVER_DOWN`, `LSFL_RECOVER_LOCK`, and `LSFL_RUNNING`.

## Control Flow
The recovery thread starts by taking `ls_in_recovery` and waits for work or down events. On recovery work, it consumes `ls_recover_args`, clears stop state if the sequence still matches, and runs the full recovery pipeline: suspend callbacks, clear inactive RSBs, snapshot roots, recover members, recover directory, release master snapshot, prepare waiters, optionally purge/remaster/recover locks, recover RSBs, purge requestqueue, wait for done, resume callbacks, enable locking, process saved requests, recover waiters, and grant locks. Stop/down events reacquire recovery locking so normal lock operations remain blocked.

## Dependencies
It depends on membership, directory, lock, AST, requestqueue, and recovery helper files. It uses kernel kthreads, waitqueues, rwsems, mutexes, jiffies timing, and lockspace reference lookup.

## Integration Points
`member.c` wakes this daemon from `dlm_ls_start()` and coordinates suspension from `dlm_ls_stop()`. Lockspace creation starts it, lockspace teardown stops it, and recovery callbacks notify filesystem users through `ls_ops`.

## Risks
The daemon is the sequencing authority for recovery, so cleanup paths must release root/master lists exactly once on every failure branch. `enable_locking()` must avoid racing with receive paths that save messages to the requestqueue. Interrupted recovery should leave the lockspace stopped and wait for a newer recovery rather than falsely completing.

## Test/Build Signals
Build signals include kthread and helper prototype compatibility. Runtime signals include one `dlm_recoverd` task per lockspace, successful completion callbacks on zero-error recovery, `-EINTR` recoveries being retried by later work, requestqueue draining after locking is re-enabled, and no stuck `LSFL_RECOVER_LOCK` after success.
