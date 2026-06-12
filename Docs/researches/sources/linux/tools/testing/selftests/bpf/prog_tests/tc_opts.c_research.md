# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_opts.c

## Purpose
This selftest validates fd-based TCX multi-program attachment through `bpf_prog_attach_opts()`, `bpf_prog_detach_opts()`, and `bpf_prog_query_opts()`. It is the non-link counterpart to `tc_links.c`, focused on option semantics, ordering, revision checks, replace/detach behavior, query ABI behavior, and maximum program count limits.

## Important APIs/data structures
- `bpf_prog_attach_opts`, `bpf_prog_detach_opts`, and `bpf_prog_query_opts` drive TCX operations by program fd and target ifindex.
- Option fields such as `flags`, `relative_fd`, `relative_id`, `replace_prog_fd`, and `expected_revision` encode before/after, append/prepend, replace, and revision constraints.
- `generate_dummy_prog()` loads a minimal SCHED_CLS program with raw BPF instructions to stress attachment count limits.
- `union bpf_attr` is used directly with `syscall(__NR_bpf, BPF_PROG_QUERY, ...)` to validate raw query ABI behavior.

## Control flow
The public `test_ns_tc_opts_*()` functions run one scenario at a time, usually for both ingress and egress. They load `test_tc_link`, obtain program fds/ids, attach programs in specific positions, query the chain, generate loopback traffic with `ping`, and assert the BPF program observation flags. Detach tests verify relative detach semantics, empty-delete behavior, and cleanup. Query tests perform two-step queries through libbpf and direct syscall paths, including small arrays, large arrays, null arrays, zero counts, and invalid flags. The max test attaches 63 dummy programs to a veth interface and expects the next attach to fail with `-ERANGE`.

## Dependencies
The file depends on `test_tc_link.skel.h`, `tc_helpers.h`, libbpf program attach/query APIs, raw `bpf()` syscall definitions, the loopback device, `ping`, and temporary veth creation through `ip`.

## Integration points
It validates the kernel's TCX multi-program attach contract as seen by fd-based libbpf APIs. It shares the `test_tc_link` BPF programs and BSS observations with the link-based tests, allowing direct behavioral comparison between program-fd and BPF-link modes.

## Risks
The file encodes many exact error codes and revision values, so small kernel ABI changes can cause failures. The max-program test consumes many program fds and must close them carefully. Because tests attach to loopback, stale state from earlier failures can influence later counts unless cleanup succeeds.

## Test/build signals
Passing signals include correct attach ordering, revision increments, query counts, program ids, expected `-ERANGE`/`-EEXIST`/`-EINVAL` failures, packet-path BSS flags after ping, and zero counts after all detach paths.
