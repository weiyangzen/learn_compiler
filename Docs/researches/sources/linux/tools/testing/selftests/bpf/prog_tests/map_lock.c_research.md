# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_lock.c

## Purpose
Stress-tests `BPF_F_LOCK` map access and BPF spin-lock protected updates under concurrent BPF execution and userspace map lookups.

## Important APIs/data structures
Loads `./test_map_lock.bpf.o` as `BPF_PROG_TYPE_CGROUP_SKB`, finds `hash_map` and `array_map`, and uses `bpf_map_lookup_elem_flags(..., BPF_F_LOCK)` plus `bpf_prog_test_run_opts`. Six pthreads run concurrently.

## Control flow
The test loads the BPF object, initializes hash key zero under `BPF_F_LOCK`, starts four threads repeatedly running the BPF program with packet data, and two threads repeatedly reading the hash and array maps under lock. Userspace readers assert `vars[0] == 0` and fields `2..16` match the random marker in `vars[1]`. All threads are joined before object close.

## Dependencies
Requires pthreads, cgroup skb test-run support, `test_map_lock.bpf.o`, and packet fixtures from `network_helpers.h`.

## Integration points
Combines userspace locked map reads with BPF spin-lock mutation, covering map value consistency under concurrent access.

## Risks
The stress loop is timing-sensitive and may not catch rare races every run. Early thread creation failure jumps to cleanup without joining previously started threads, though normal selftest environments expect creation to succeed.

## Test/build signals
A pass is no assertion failure from four BPF runner threads or two locked-reader threads across 10,000 iterations each.
