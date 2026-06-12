# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/refcounted_kptr.c

## Purpose
This test group validates refcounted kptr ownership, verifier failures, wrong-owner runtime cases, and per-CPU hash refcount leak behavior.

## Important APIs/data structures
- `test_refcounted_kptr()` and `test_refcounted_kptr_fail()` delegate to success/failure skeleton groups.
- `test_refcounted_kptr_wrong_owner()` runs three named programs from `refcounted_kptr.skel.h` with `pkt_v4`.
- `test_percpu_hash_refcounted_kptr_refcount_leak()` allocates per-CPU values, updates `percpu_hash`, runs leak/check programs, and checks retval values.

## Control flow
The basic entry points run `RUN_TESTS` groups. The wrong-owner test loads the success skeleton and runs three programs that are expected to complete with zero retval while exercising ownership checks internally. The per-CPU hash test determines CPU count, allocates a per-CPU value buffer, initializes the map, runs `percpu_hash_refcount_leak` expecting retval `2`, updates the map again, then runs `check_percpu_hash_refcount` expecting retval `1`.

## Dependencies
Requires generated success/failure skeletons, packet fixtures, per-CPU map value sizing based on `libbpf_num_possible_cpus()`, and kernel kptr/refcount support.

## Integration points
The user-space harness drives both verifier-oriented skeleton groups and runtime map/program checks. It uses map update APIs to create the per-CPU hash state consumed by BPF programs.

## Risks
Per-CPU value sizing must match kernel expectations exactly. Expected retval values are BPF-side contracts. Refcounting verifier behavior can evolve and affect expected-failure skeletons.

## Test/build signals
Pass requires `RUN_TESTS` groups to match expectations, wrong-owner programs to run with zero retval, per-CPU map updates to succeed, and leak/check programs to return `2` then `1`.
