# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_noinline.c

## Purpose
Tests a non-inlined XDP load balancer program for IPv4 and IPv6 packet handling and per-CPU stats accumulation.

## Important APIs/Data Structures
Uses `test_xdp_noinline` skeleton, maps `vip_map`, `ch_rings`, `reals`, and `stats`, local VIP/real structs, `bpf_num_possible_cpus`, packet fixtures, and `bpf_prog_test_run_opts`.

## Control Flow
The test loads the skeleton, seeds maps for a VIP and real backend, runs IPv4 ingress and checks return, output size, and magic destination, runs IPv6 similarly, then sums per-CPU stats and checks expected byte and packet totals for two repeated test runs.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, `test_xdp_noinline.skel.h`, and constants such as `VIP_NUM`, `MAGIC_VAL`, `MAGIC_BYTES`, and `NUM_ITER` from the BPF/test headers.

## Integration Points
Integrates map-driven XDP packet translation with per-CPU accounting and program-test-run packet fixtures.

## Risks
Stats expectations depend on repeat count and both IPv4/IPv6 paths updating the same VIP counter. Struct layout mismatches in local map values would break map-driven behavior.

## Test/Build Signals
Success includes `retval == 1`, output sizes 54 and 74, magic value written for both families, bytes equal `MAGIC_BYTES * NUM_ITER * 2`, and packets equal `NUM_ITER * 2`.
