# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/rcu_read_lock.c

## Purpose
This test validates BPF `bpf_rcu_read_lock()`/RCU pointer rules across success, acquire, improper region, and misuse cases.

## Important APIs/data structures
- `cgroup_id` is shared setup state for cgroup-related BPF logic.
- `test_success()` and `test_rcuptr_acquire()` load/run positive programs from `rcu_read_lock.skel.h`.
- `inproper_region_tests[]` and `rcuptr_misuse_tests[]` list expected-failure program names.
- Uses cgroup helpers and BTF APIs included at the top.

## Control flow
The entry point runs positive subtests and then iterates named negative programs. Positive paths load the skeleton, attach or test-run as required, and validate BPF-side fields. Negative paths selectively autoload a single program and expect verifier rejection for improper RCU regions or incorrect RCU pointer usage.

## Dependencies
Requires generated skeleton, cgroup setup helpers, kernel BTF availability, and verifier support for RCU read-lock annotations.

## Integration points
The test bridges cgroup helper setup, BPF program autoload control, and verifier expectations. It uses program names as the contract for negative cases.

## Risks
The source uses the spelling `inproper_region`, so any report or tooling should preserve actual identifier names. Verifier diagnostics and accepted/rejected cases can change as RCU pointer rules evolve.

## Test/build signals
Pass requires positive programs to load/run and named negative programs to fail verification as expected.
