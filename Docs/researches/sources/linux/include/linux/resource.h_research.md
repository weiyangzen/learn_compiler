# Research: sources/linux/include/linux/resource.h

## Purpose
This header wraps UAPI resource definitions and declares the kernel `getrusage` helper for collecting resource usage for a task. It is a bridge between `uapi/linux/resource.h` types and internal task accounting.

## Important APIs/data structures
It includes `uapi/linux/resource.h`, which provides `struct rusage` and related constants. It forward-declares `struct task_struct` and declares `void getrusage(struct task_struct *p, int who, struct rusage *ru);`.

## Control flow
There is no inline logic. Callers pass a task, a selector such as the `who` value used by resource accounting, and an output `struct rusage`; the implementation fills usage fields.

## Dependencies
The direct dependency is the UAPI resource header. The function declaration depends on the scheduler task type, represented here by forward declaration.

## Integration points
It integrates syscall/resource-accounting code with kernel callers that need rusage data for a given task. It also keeps internal code aligned with UAPI `struct rusage`.

## Risks
Callers must pass a valid task and output buffer and must understand the locking/lifetime rules enforced by the implementation. Confusing UAPI and internal accounting semantics can lead to inconsistent reporting.

## Test/build signals
Signals include build coverage for callers of `getrusage`, syscall tests for rusage reporting, task lifetime/locking tests around accounting, and ABI checks for UAPI `struct rusage`.
