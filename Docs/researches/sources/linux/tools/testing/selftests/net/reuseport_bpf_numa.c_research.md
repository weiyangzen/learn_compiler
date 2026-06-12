# Research: sources/linux/tools/testing/selftests/net/reuseport_bpf_numa.c

## Purpose

`reuseport_bpf_numa.c` tests eBPF reuseport selection based on NUMA node ID. It creates one socket per possible NUMA node and verifies traffic sent while pinned to a node is selected by an eBPF program returning `bpf_get_numa_node_id()`.

## Important APIs/Data Structures

- `build_rcv_group()` creates UDP/TCP reuseport sockets for IPv4 or IPv6.
- `attach_bpf()` loads an eBPF socket filter that calls `BPF_FUNC_get_numa_node_id` and attaches it as a reuseport selector.
- `send_from_node()` uses `numa_run_on_node()` before sending one byte.
- `receive_on_node()` compares the epoll-ready socket index with the target node.
- `numa_nodes_ptr` filters iteration to nodes that are present.

## Control Flow

`main()` creates a new network namespace, checks `numa_available()`, determines `numa_max_node() + 1`, allocates receive fds, and runs UDP/TCP tests over IPv4 and IPv6. Each test builds the socket group, attaches eBPF, registers epoll, sends from present nodes in forward and reverse order, verifies selected socket index, and closes fds.

## Dependencies

It depends on libnuma headers/library, NUMA API support, eBPF socket filters, `SO_ATTACH_REUSEPORT_EBPF`, network namespace unshare, loopback, IPv4/IPv6, TCP/UDP, and kselftest skip helpers.

## Integration Points

The file integrates reuseport BPF with the kernel NUMA helper `bpf_get_numa_node_id()` and userspace NUMA placement through libnuma. It skips cleanly when NUMA API support is unavailable.

## Risks

Node IDs must align with socket indexes, so sparse/high node IDs can allocate many unused fds. NUMA placement may be constrained by cgroups or system policy. eBPF verifier or helper availability changes can affect loading.

## Test/Build Signals

No NUMA API support produces a kselftest skip. Passing tests print `send node X, receive socket Y` and final `SUCCESS`. Mismatches exit nonzero with `node id/receive socket mismatch`.
