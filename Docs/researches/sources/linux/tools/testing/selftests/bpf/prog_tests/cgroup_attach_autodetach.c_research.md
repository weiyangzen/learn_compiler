# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_attach_autodetach.c

## Purpose
Tests that cgroup-attached programs are automatically detached and freed when their cgroup is removed without explicit detach.

## Important APIs/data structures
Uses a hand-written `BPF_PROG_TYPE_CGROUP_SKB` instruction array, `bpf_test_load_program`, `bpf_prog_attach`, `bpf_prog_query`, `bpf_prog_get_fd_by_id`, and cgroup helper APIs.

## Control flow
The serial test loads two allow programs, creates and joins a cgroup, attaches both to egress with multi-attach, queries program IDs, runs ping traffic, closes program and cgroup FDs, cleans up the cgroup environment without detaching, then polls program IDs for disappearance.

## Dependencies
Depends on cgroup environment setup, `ping`, cgroup skb program support, and asynchronous kernel cleanup of cgroup attachments.

## Integration points
Validates lifecycle behavior between cgroup destruction and BPF program references.

## Risks
The polling loop is timing-sensitive and can take up to five seconds. Memory allocation is used to pin the original cgroup long enough to exercise delayed cleanup.

## Test/build signals
Pass signals include successful attach/query/ping and eventual failure of `bpf_prog_get_fd_by_id` for each remembered program ID.
