# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_nf.c

## Purpose

This file tests BPF netfilter connection-tracking kfuncs in XDP and TC/SKB contexts and verifies expected verifier failures for invalid conntrack pointer lifetimes, null trusted arguments, and disallowed writes.

## Important APIs/data structures

- Skeletons: `test_bpf_nf` for successful conntrack tests and `test_bpf_nf_fail` for negative verifier cases.
- `test_bpf_nf_fail_tests[]` maps BPF program names to verifier log substrings expected on failure.
- Test modes `TEST_XDP` and `TEST_TC_BPF`.
- Conntrack status constants from `nf_conntrack_common.h`, combined in `IPS_STATUS_MASK`.
- `bpf_prog_test_run_opts` drives packet execution using `pkt_v4`.

## Control flow

`test_bpf_nf()` runs two positive subtests and then iterates over all negative verifier cases. `test_bpf_nf_ct()` first checks for `iptables-legacy`, loads the success skeleton, installs a raw table rule that enables connection tracking and marks packets, starts a TCP server, creates a client connection, accepts it, and records tuple values in BPF `.bss`. It then chooses the XDP or SKB test program and executes it with `bpf_prog_test_run_opts`. Userspace asserts expected BPF-side return codes for invalid options, failed lookups, allocation and insertion success, timeout/status changes, NAT changes, zone handling, and existing connection lookup.

`test_bpf_nf_ct_fail()` opens the fail skeleton with a kernel verifier log buffer, enables autoload for one named program, expects skeleton load failure, and checks that the verifier log contains the expected message.

## Dependencies

The file depends on `test_progs.h`, `network_helpers.h`, netfilter conntrack headers, `iptables-legacy`, IPv4 TCP loopback, and the two generated skeletons. The positive path assumes a kernel with BPF conntrack kfunc support and working raw table conntrack activation.

## Integration points

The exported entrypoint is `test_bpf_nf()`. It integrates BPF program test-run execution with real socket state and an iptables rule to create/mark conntrack entries. Verifier-log matching integrates with libbpf object open options and per-program autoload control.

## Risks

The test depends on external `iptables-legacy` availability and mutable firewall state. Cleanup deletes the iptables rule with a best-effort `system()` call, so interrupted runs can leave state behind. Timeout assertions allow only a small range, which can be sensitive to scheduling delays. Verifier error string checks may need updates when kernel diagnostics change.

## Test/build signals

Build success requires both netfilter skeletons. Runtime success requires `iptables-legacy --version`, socket setup, packet test-run success, all BPF-side conntrack result fields matching expected values, and every negative program failing load with its expected verifier message.
