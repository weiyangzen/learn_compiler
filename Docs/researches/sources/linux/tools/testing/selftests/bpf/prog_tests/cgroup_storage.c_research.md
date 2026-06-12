# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_storage.c

## Purpose
Tests cgroup storage map behavior in packet filtering and verifies an out-of-bounds access regression path for cgroup storage.

## Important APIs/data structures
Uses `cgroup_storage.skel.h`, `struct bpf_cgroup_storage_key`, `bpf_map__get_next_key`, `bpf_map__lookup_elem`, `bpf_map__update_elem`, `bpf_program__attach_cgroup`, network namespace helpers, and `PING_CMD`.

## Control flow
`test_cgroup_storage()` joins a cgroup, creates a network namespace, loads and attaches the skeleton, runs ping repeatedly to verify alternating allow/drop behavior, reads and increments cgroup storage, then verifies only one storage key exists. `test_cgroup_storage_oob()` attaches a program to a socket-create hook and creates a UDP socket to trigger the OOB regression check.

## Dependencies
Depends on cgroup helpers, network namespace commands, loopback setup, ping, generated skeleton, cgroup storage maps, and socket creation.

## Integration points
Validates cgroup local storage as persistent per-cgroup state shared between BPF execution and user-space map operations.

## Risks
Ping and namespace setup are environment-sensitive. The OOB subtest passes by absence of kernel crash/KASAN report, so user-space assertions are limited.

## Test/build signals
Pass signals include expected ping success/failure pattern, successful storage lookup/update, `ENOENT` for no second key, and successful socket creation without triggering kernel failure in the OOB subtest.
