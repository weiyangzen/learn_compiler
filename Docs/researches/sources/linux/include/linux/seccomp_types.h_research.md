# Research: sources/linux/include/linux/seccomp_types.h

## Purpose
This header defines the per-task seccomp state type used by scheduler and task structures without pulling in the full seccomp enforcement interface.

## Important APIs/Data Structures
When `CONFIG_SECCOMP` is enabled, `struct seccomp` contains `mode`, `atomic_t filter_count`, and a pointer to `struct seccomp_filter`. When disabled, `struct seccomp` and `struct seccomp_filter` are empty declarations so embedding code can compile without seccomp support.

## Control Flow
There is no executable control flow in this header. Runtime control flow is represented by the state fields: syscall-entry code reads `mode`, seccomp filter handling manages `filter_count`, and filter evaluation follows `filter`.

## Dependencies
The header includes `linux/types.h` and uses `atomic_t` when seccomp is enabled. It is controlled by `CONFIG_SECCOMP`.

## Integration Points
The structure is embedded in task-related data and accessed by `seccomp.h` helpers, syscall-entry code, fork/exit paths, and BPF seccomp filter management.

## Risks
The comment states that `filter` is accessed without locking during syscall entry and must only be accessed from the context of `current`. Mismanaging that lifetime or accessing it from the wrong context can create races or security bugs.

## Test/Build Signals
Build coverage should include seccomp-enabled and disabled configurations. Runtime signals are indirect: filter count consistency, correct seccomp mode reporting, and lack of use-after-free during syscall filtering.
