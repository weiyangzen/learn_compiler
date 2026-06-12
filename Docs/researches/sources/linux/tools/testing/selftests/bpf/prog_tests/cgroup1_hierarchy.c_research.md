# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup1_hierarchy.c

## Purpose
Tests BPF cgroup v1 hierarchy ID and ancestor lookup behavior from LSM programs, including invalid hierarchy, cgroup ID, and level cases.

## Important APIs/data structures
Uses `test_cgroup1_hierarchy.skel.h`, cgroup helpers for classid environment setup, `bpf_program__set_attach_target`, `bpf_program__attach_lsm`, `bpf_program__attach_trace`, and skeleton BSS fields for target PID, hierarchy ID, ancestor cgroup ID, and level.

## Control flow
The test opens the skeleton, targets `bpf_fentry_test1`, loads it, sets up cgroup v2 plus net_cls cgroup v1 classid environment, joins classid, records IDs, and runs subtests that attach LSM programs before attempting fentry attachment. Some cases expect fentry attach failure; invalid cases expect success because the LSM condition does not block.

## Dependencies
Depends on cgroup v1 `net_cls` support, cgroup helper setup, LSM and fentry attach support, and the named kernel fentry target.

## Integration points
Exercises cgroup v1 ancestor helper behavior in BPF LSM programs and how that affects later BPF attachment operations.

## Risks
The environment setup is complex and can fail if cgroup v1 classid is unavailable. Expected attach success/failure is controlled by skeleton BSS values.

## Test/build signals
Pass signals include successful classid setup, valid hierarchy/current cgroup IDs, expected null or non-null fentry links per case, and clean link destruction.
