# Research: sources/linux/fs/dlm/recover.h

## Purpose
This header declares DLM recovery-stage helpers used by the recovery daemon and recovery message handlers.

## Important APIs/Data Structures
It exposes recovery waits, status getters/setters, master recovery, lock recovery, recovered-lock completion, inactive cleanup, and final RSB recovery.

## Control Flow
The declared API follows the recovery daemon sequence: synchronize membership, directory, locks, and done barriers; remaster resources; rebuild lock copies; then finalize RSB state.

## Dependencies
It depends on DLM internal types including `struct dlm_ls`, `struct dlm_rsb`, `struct dlm_rcom`, and kernel list heads.

## Integration Points
`recoverd.c` is the main caller. `rcom.c` uses reply/completion hooks. Other lockspace code uses status helpers to publish recovery stage progress.

## Risks
Callers must use the active recovery sequence consistently and handle `-EINTR` as a recoverable stop/restart condition.

## Test/Build Signals
Build signals are prototype consistency. Runtime signals are successful recovery barrier progression and no leaked recovery references after interrupted recovery.
