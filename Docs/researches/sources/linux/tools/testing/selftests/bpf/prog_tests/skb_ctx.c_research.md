# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/skb_ctx.c

## Purpose
This test validates `bpf_prog_test_run_opts()` context input/output handling for `struct __sk_buff` with a `BPF_PROG_TYPE_SCHED_CLS` program. It verifies both negative validation of unsupported context fields and positive mutation of writable fields by the BPF program.

## Important APIs/data structures
The central structure is `struct __sk_buff`, initialized with control buffer, priority, ifindexes, timestamps, wire length, GSO fields, mark, and hardware timestamp. `LIBBPF_OPTS(bpf_test_run_opts)` supplies packet data from `pkt_v4` and passes the same skb as `ctx_in` and `ctx_out`.

## Control flow
`test_skb_ctx()` loads `test_skb_ctx.bpf.o` as a sched-classifier program. It first checks that non-null context pointers with zero context sizes are rejected. It then sets fields that test-run forbids userspace to provide (`len`, `tc_index`, `hash`, and `sk`) and asserts each run fails. After restoring valid context, it runs the program and verifies return value, output context size, and expected increments or preservation for selected fields.

## Dependencies
The test depends on `test_progs.h`, `network_helpers.h` for `pkt_v4`, libbpf's raw object test loading, and kernel support for sched-cls test runs with skb context.

## Integration points
It integrates the BPF verifier/test-run API with the selftest packet fixture. It is a user-space contract test for how `bpf_prog_test_run_opts()` accepts and returns skb context state.

## Risks
Field validation is tightly coupled to kernel test-run policy for `__sk_buff`. New fields or policy changes can require test updates. Because it directly loads `./test_skb_ctx.bpf.o`, build layout and working directory matter.

## Test/build signals
Success requires rejection of invalid context sizes and forbidden input fields, followed by a successful test run where BPF-updated `cb`, priority, timestamp, and mark values match expected values. Build requires `test_skb_ctx.bpf.o` to exist.
