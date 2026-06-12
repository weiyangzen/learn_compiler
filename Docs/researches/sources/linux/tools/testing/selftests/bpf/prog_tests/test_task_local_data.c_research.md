# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_task_local_data.c

## Purpose
This test validates the userspace task-local-data helper library and its interaction with BPF maps across basic per-thread isolation, concurrent key creation races, and dynamic data size limits.

## Important APIs/data structures
It uses `task_local_data.h` with `TLD_DEFINE_KEY`, `tld_create_key()`, `tld_get_data()`, `tld_free()`, and internal `tld_meta_p` reset. `struct test_tld_struct` is a multi-field value type. The generated `test_task_local_data` skeleton exposes `tld_data_map` and `task_main` program, whose BSS mirrors values read by BPF.

## Control flow
`test_task_local_data()` runs basic, race, small dynamic-size, and zero dynamic-size subtests. The basic test creates keys, checks capacity/duplicate errors, spawns 32 threads, writes thread-specific values, runs `task_main` under a mutex, and confirms values remain local. The race test repeatedly creates keys from many threads and verifies no address collisions. The dynamic-size test creates as many int keys as the configured size permits and validates overflow behavior.

## Dependencies
Dependencies include pthreads, `bpf/btf.h`, the task-local-data helper header, page-size assumptions, and the generated skeleton.

## Integration points
This file bridges a userspace helper library, per-task mmap/map storage, BPF prog test-run, and multithreaded stress.

## Risks
It deliberately touches helper internals in `reset_tld()`, which is safe only because subtests are sequential. Race coverage is timing-dependent and can expose nondeterministic failures.

## Test/build signals
Pass requires expected `-E2BIG`, `-EEXIST`, and `-ENOSPC` key errors, no pthread creation/join failures, correct BSS values from `task_main`, and no TLD data overlap.
