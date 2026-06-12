# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_local_storage.c

## Purpose
This file tests BPF task local storage features across syscall enter/exit, exit credentials, recursion protection, deadlock avoidance, user pointer storage, update failure modes, invalid map definitions, and generated negative tests.

## Important APIs/data structures
It uses skeletons `task_local_storage`, `task_local_storage_exit_creds`, `task_ls_recursion`, `task_storage_nodeadlock`, `task_ls_uptr`, `uptr_update_failure`, `uptr_failure`, and `uptr_map_failure`. Important user data include aligned `struct user_data` instances `udata` and `udata2`, `struct value_type`, `struct value_lock_type`, pidfds, eventfds, BTF map creation options, and BSS counters/errors.

## Control flow
The top-level test runs subtests for syscall enter/exit counting, exit_creds null-pointer behavior after RCU synchronization, recursion miss accounting with pidfd-keyed maps, preemption/deadlock stress with 32 socket-creating threads, user pointer translation across parent/child processes, page-boundary validation, update error cases, invalid map creation cases, and generated failure tests. Each subtest loads the relevant skeleton, attaches or creates maps, triggers syscalls or threads, and validates BSS counters or map values.

## Dependencies
Dependencies include pidfd syscalls, pthreads, eventfd, mmap, BTF loading, cgroup/socket hooks in companion programs, kernel task local storage support, user pointer support, and generated skeletons.

## Integration points
The file is a major integration point between task local storage maps, task lifecycle hooks, syscalls, user-space pidfds, BTF-described map values, and user pointer translation. It also uses `bpf_prog_get_info_by_fd` to validate recursion miss counters.

## Risks
The stress tests are concurrency-sensitive and may skip or behave differently without preemption. User pointer tests depend on page alignment and parent-versus-child address-space behavior. RCU waiting for exit_creds uses a bounded polling loop. Map-creation errno expectations depend on kernel validation rules.

## Test/build signals
Passing signals include exact enter/exit counts, valid/null pointer counts for exit_creds, expected map values and recursion miss counts, zero busy errors in deadlock tests, expected MAGIC_VALUE-derived user-data results, correct `EOPNOTSUPP`/`ENOENT`/`EEXIST`/`E2BIG`/`EINVAL` failures, and passing generated negative tests.
