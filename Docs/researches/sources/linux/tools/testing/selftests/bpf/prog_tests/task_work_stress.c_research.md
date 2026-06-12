# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_work_stress.c

## Purpose
This file stress-tests BPF task work scheduling and deletion. It verifies that many concurrent schedulers can enqueue callbacks, that contention produces schedule errors, and that optional deletion cancels some callbacks.

## Important APIs/data structures
The file defines `struct test_data` with a program FD and atomic exit flag. It uses the `task_work_stress` skeleton, BPF programs `schedule_task_work` and `delete_task_work`, `bpf_prog_test_run_opts`, pthreads, atomics, and environment variable `BPF_TASK_WORK_TEST_TIME`.

## Control flow
`task_work_run()` opens the skeleton, enables autoload for scheduler and deleter programs, loads it, starts 16 scheduler threads running the scheduler program until told to exit, optionally enables a deleter thread, sleeps for the configured duration, stops and joins threads, then checks BSS counters. `test_task_work_stress()` runs `no_delete` and `with_delete` subtests.

## Dependencies
Dependencies include generated skeleton support, BPF task work kfunc/helper support in the companion object, pthreads, C atomics, and `bpf_prog_test_run_opts`.

## Integration points
The test integrates BPF task-work runtime behavior with high-concurrency userspace test-run loops. BSS counters report scheduled, successful, error, and deleted callback counts.

## Risks
The test is timing- and contention-sensitive. The default one-second duration can be changed by environment, which affects how much work is observed. Thread startup failures lead to early cancellation and can reduce signal strength.

## Test/build signals
Passing signals are `callback_scheduled > 0`, `schedule_error > 0`, equality of callback success and scheduled count when deletion is disabled, and `delete_success > 0` plus fewer successful callbacks than scheduled when deletion is enabled.
