# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/flow_dissector_load_bytes.c

## Purpose
Checks that `bpf_skb_load_bytes()` is unavailable in skb-less flow dissector context by loading a raw instruction program and confirming the helper call fails at runtime.

## Important APIs/Data Structures
Uses a hand-written `struct bpf_insn` array, `BPF_PROG_TYPE_FLOW_DISSECTOR`, `bpf_test_load_program()`, `bpf_prog_test_run_opts()`, `struct bpf_flow_keys`, and `pkt_v4` from network helpers.

## Control Flow
The test loads the minimal flow dissector program, runs it with IPv4 packet input, and expects the helper call to return non-zero, causing the program to return `BPF_OK` instead of `BPF_DROP`.

## Dependencies
Depends on libbpf instruction macros, `test_progs.h`, `network_helpers.h`, and kernel support for BPF flow dissector test-run.

## Integration Points
Directly probes helper availability semantics for flow dissector programs without relying on a generated skeleton.

## Risks
The test assumes skb-less context for `BPF_PROG_TYPE_FLOW_DISSECTOR` test-run. Helper policy changes would alter the expected return path.

## Test/Build Signals
Expected signals are successful program load, successful test-run, unchanged output size equal to `struct bpf_flow_keys`, and `topts.retval == BPF_OK`.
