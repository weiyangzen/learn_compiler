# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/res_spin_lock.c

## Purpose
This file tests BPF resource spin lock behavior, including verifier failure cases, successful deadlock detection, and a module-backed stress path.

## Important APIs/data structures
- `test_res_spin_lock_failure()` runs `RUN_TESTS(res_spin_lock_fail)`.
- `spin_lock_thread()` repeatedly test-runs a program until `skip` is set or an error appears.
- `test_res_spin_lock_success()` runs AA and ABBA deadlock scenarios from `res_spin_lock.skel.h`.
- `serial_test_res_spin_lock_stress()` loads/unloads `bpf_test_rqspinlock.ko` for stress.

## Control flow
The success test skips on single-CPU systems, loads the skeleton, runs simple AA/held-lock-max programs expecting success, then launches 16 threads repeatedly running the AB lock program. The main thread repeatedly runs the BA program until retval or BSS error reports deadlock. It stops workers, joins them, and asserts BSS error and retval are `-EDEADLK`. The stress test requires at least three possible CPUs, loads a kernel module, sleeps, and unloads it.

## Dependencies
Requires multi-CPU systems for success/stress paths, pthreads, packet fixture `pkt_v4`, generated success/failure skeletons, and optionally `bpf_test_rqspinlock.ko`.

## Integration points
The test combines userspace thread concurrency with BPF program lock ordering. The module stress path reaches outside skeleton tests into loadable kernel module behavior.

## Risks
Concurrency and timing can be flaky under heavy load. The global `skip` flag is volatile and shared across threads. Module loading requires privileges and module availability.

## Test/build signals
Pass requires failure skeleton expectations, success programs returning zero where expected, ABBA path producing `-EDEADLK`, all worker threads joining cleanly, and stress module load/unload success when not skipped.
