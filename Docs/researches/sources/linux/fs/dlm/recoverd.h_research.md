# Research: sources/linux/fs/dlm/recoverd.h

## Purpose
This header declares the lifecycle and pause/resume API for the DLM recovery daemon.

## Important APIs/Data Structures
It declares `dlm_recoverd_start()`, `dlm_recoverd_stop()`, `dlm_recoverd_suspend()`, and `dlm_recoverd_resume()` for `struct dlm_ls`.

## Control Flow
Lockspace setup starts the daemon, lockspace teardown stops it, and membership stop logic suspends/resumes it while resetting recovery state.

## Dependencies
The API depends on DLM lockspace structures and the kernel thread implementation in `recoverd.c`.

## Integration Points
`member.c` uses suspend/resume around recovery state clearing. Lockspace lifecycle code uses start/stop to bind the daemon to a lockspace.

## Risks
Suspend/resume is mutex-based and must be balanced; failing to resume would block future recovery work.

## Test/Build Signals
Build signals include matching prototypes. Runtime signals include successful daemon creation, clean `kthread_stop()`, and stop/start recovery paths not deadlocking around suspend/resume.
