# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/skb_helpers.c

## Purpose
This small selftest verifies skb-related BPF helpers under `bpf_prog_test_run_opts()` for a sched-classifier program. It supplies a minimal `__sk_buff` context with wire length and GSO metadata and checks that the BPF helper test program runs successfully.

## Important APIs/data structures
The test uses `struct __sk_buff` fields `wire_len`, `gso_segs`, and `gso_size`, the packet fixture `pkt_v4`, and `LIBBPF_OPTS(bpf_test_run_opts)`. It loads `test_skb_helpers.bpf.o` with `bpf_prog_test_load()` as `BPF_PROG_TYPE_SCHED_CLS`.

## Control flow
`test_skb_helpers()` initializes skb context and test-run options, loads the BPF object, runs the program once with the packet and context, asserts the test run succeeds, and closes the object.

## Dependencies
Dependencies are `test_progs.h`, `network_helpers.h`, libbpf program load/test-run APIs, and the built `test_skb_helpers.bpf.o` object.

## Integration points
The file is a harness around a companion BPF program; all helper-specific assertions are expected to be encoded in the BPF program's return behavior or verifier acceptance. The user-space side validates that the program can be loaded and executed with realistic skb metadata.

## Risks
A failure can indicate helper behavior changes, invalid context expectations, missing test object, or unsupported sched-cls test-run behavior. The user-space harness itself does not inspect BPF-side detailed state.

## Test/build signals
Passing requires `bpf_prog_test_load()` and `bpf_prog_test_run_opts()` to return success. The build must produce `test_skb_helpers.bpf.o` in the expected working directory.
