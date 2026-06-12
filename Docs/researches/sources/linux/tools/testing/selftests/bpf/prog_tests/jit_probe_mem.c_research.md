# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/jit_probe_mem.c

## Purpose
Tests JIT handling of probe memory accesses by running a BPF program over a packet and checking a computed total.

## Important APIs/Data Structures
Uses `jit_probe_mem.skel.h`, `bpf_prog_test_run_opts()`, program `test_jit_probe_mem`, `pkt_v4`, and skeleton data field `total_sum`.

## Control Flow
The test opens/loads the skeleton, runs the target program once with IPv4 packet input, expects successful test-run and zero BPF retval, then checks `total_sum == 192`.

## Dependencies
Requires generated skeleton, network packet fixture, and kernel/JIT support for the probe memory behavior under test.

## Integration Points
Links packet test-run execution to BPF program data-section side effects used to validate JIT memory access semantics.

## Risks
The expected sum is coupled to the BPF program and packet fixture. Non-JIT execution may still run but the test is intended to protect JIT lowering behavior.

## Test/Build Signals
Passing signals are successful skeleton load, successful test-run, zero retval, and `total_sum` equal to 192.
