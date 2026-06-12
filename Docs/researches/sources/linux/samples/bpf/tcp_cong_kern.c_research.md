# Research: sources/linux/samples/bpf/tcp_cong_kern.c

## Purpose
- Sock_ops sample that requests ECN and switches matching IPv6 connections to the `nv` congestion-control algorithm.

## Important APIs/Data Structures
- `bpf_cong()` compares IPv6 local and remote prefixes to choose same-datacenter flows.
- `bpf_setsockopt(..., TCP_CONGESTION, "nv", ...)` updates active and passive established sockets.
- `BPF_SOCK_OPS_NEEDS_ECN` returns `1` to request ECN for matching flows.
- `SEC("sockops")` marks the single entry point; `char _license[] SEC("license") = "GPL"` enables GPL-only helpers.
- `skops->op`, address fields, and port fields gate when the program replies with a value or applies socket options.

## Control Flow
- Non-matching flows return `-1` immediately.
- Matching flows branch on sock_ops operation: ECN request returns true, established callbacks set TCP congestion control.
- Unhandled operations normally set `rv` to `-1`, store it in `skops->reply`, and return `1` to let the sock_ops hook consume the reply.

## Dependencies
- Depends on cgroup sock_ops attachment support and `struct bpf_sock_ops` fields provided by `<uapi/linux/bpf.h>`.
- Uses TCP/socket option constants from Linux UAPI headers and BPF helpers such as `bpf_setsockopt()`, `bpf_getsockopt()`, and `bpf_printk()`.

## Integration Points
- The program is loaded as a `SEC("sockops")` BPF object and attached with a command such as `bpftool cgroup attach $cg sock_ops $prog`.
- Its only return channel is `skops->reply`, so user-visible behavior is observed through TCP option changes, kernel traces, or connection behavior.

## Risks
- The logic is intentionally sample-oriented and uses hard-coded ports, address-prefix checks, or constants that are unsuitable as a generic policy.
- Incorrect attachment scope affects every matching socket in the cgroup, and verifier or helper availability depends on kernel configuration.

## Test/Build Signals
- Build signal is successful compilation as a BPF object with GPL license metadata.
- Runtime signal is successful cgroup sock_ops attachment plus expected TCP behavior or `bpf_printk()` traces for handled operations.
