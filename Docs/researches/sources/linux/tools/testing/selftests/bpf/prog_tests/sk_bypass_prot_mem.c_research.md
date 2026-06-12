# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sk_bypass_prot_mem.c

## Purpose
This test validates socket protected-memory bypass behavior for TCP/UDP over IPv4/IPv6, both via sysctl and via a BPF cgroup socket-create program.

## Important APIs/data structures
- Constants derive send volume from page size: `NR_PAGES`, `NR_SOCKETS`, `BUF_TOTAL`, `BUF_SINGLE`, and `NR_SEND`.
- `struct test_case` binds protocol family/type to socket creation and memory accounting callbacks.
- `tcp_create_sockets()` creates connected TCP pairs; `udp_create_sockets()` creates connected UDP sockets.
- `check_bypass()` sends enough data to allocate pages, samples memory before/after, and asserts whether accounting grew.
- `run_test()` manages skeleton, cgroup, netns, sysctl toggles, and BPF attach.

## Control flow
For each test case, the harness loads/attaches `sk_bypass_prot_mem`, joins a cgroup, creates and enters a netns, and first checks normal behavior with bypass disabled. It writes `/proc/sys/net/core/bypass_prot_mem` to `1` and expects memory accounting not to grow significantly, writes it back to `0`, attaches the BPF `sock_create` cgroup program, and expects bypass behavior again. UDP queues are drained before close to avoid delayed memory accounting effects.

## Dependencies
Requires generated skeleton, cgroup BPF attach, netns helpers, sysctl write access for `bypass_prot_mem`, socket helpers, and BPF-side memory accounting fields for TCP/UDP.

## Integration points
The test combines BPF cgroup policy, global netns sysctl behavior, socket memory accounting, and protocol-specific socket setup. BPF BSS activation flags tell user space when memory counters are ready.

## Risks
Memory accounting thresholds are approximate (`+10` versus `+NR_PAGES`) and may be sensitive to kernel changes. Sysctl availability and write permissions are required. UDP receive queues need explicit draining to stabilize accounting.

## Test/build signals
Pass requires normal mode to increase memory by more than `NR_PAGES`, sysctl and BPF bypass modes to keep growth within the small threshold, and all TCP/UDP IPv4/IPv6 subtests to complete.
