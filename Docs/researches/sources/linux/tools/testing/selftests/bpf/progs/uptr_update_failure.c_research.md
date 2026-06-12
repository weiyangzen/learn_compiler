# Research: sources/linux/tools/testing/selftests/bpf/progs/uptr_update_failure.c

## Purpose
This program supports tests that reject unsafe updates of map values containing uptr fields. It provides a map and a small syscall program tied to uptr-bearing data.

## Important APIs and Data Structures
`datamap` stores the shared uptr test structure. The `not_used` syscall program uses task storage and a spin lock, with helpers `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_spin_lock`, and `bpf_spin_unlock`.

## Control Flow
The program body obtains current task context, retrieves storage, and exercises locked access to the map value shape. The broader failure condition is expected from userspace update validation rather than from a complex runtime path in this BPF function.

## Dependencies
The file depends on uptr test common types, task storage support, and BPF spin lock support.

## Integration Points
Userspace uses the object's map definition to attempt invalid updates of values containing uptr fields and can load the syscall program as part of the object.

## Risks
The exact failure may occur at map update time, not verifier time. Confusing these phases can make diagnostics harder to interpret.

## Test/Build Signals
Successful compilation and object load are expected up to the point where invalid map updates are attempted; those updates should be rejected.
