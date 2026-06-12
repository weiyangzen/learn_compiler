# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pkt_md_access.c

## Purpose
This test validates metadata access in a SCHED_CLS packet BPF program using a known IPv4 packet fixture.

## Important APIs/data structures
- `test_pkt_md_access()` loads `./test_pkt_md_access.bpf.o` as `BPF_PROG_TYPE_SCHED_CLS`.
- Uses `pkt_v4` as `data_in` and runs the program ten times through `bpf_prog_test_run_opts()`.

## Control flow
The object is loaded, the program is executed with the IPv4 packet, and the test asserts both the test-run syscall and BPF retval are zero. The BPF object is then closed.

## Dependencies
Requires `test_pkt_md_access.bpf.o`, `network_helpers.h`, and test-run support for SCHED_CLS programs.

## Integration points
The harness only sees return status; the BPF object contains the metadata-access logic under test.

## Risks
Coverage is narrower than `pkt_access.c` because it only uses IPv4 and a repeat count of ten. Any metadata contract changes must be reflected in the BPF object.

## Test/build signals
Pass requires successful program load, successful `bpf_prog_test_run_opts()`, and zero `topts.retval`.
