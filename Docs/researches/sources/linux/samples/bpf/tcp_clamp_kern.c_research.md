# Research: sources/linux/samples/bpf/tcp_clamp_kern.c

## Purpose
- Sock_ops sample that combines receive-window, buffer, send-cwnd clamp, and SYN timeout policy for same-datacenter IPv6 flows.

## Important APIs/Data Structures
- `bpf_clamp()` sets 150 KB buffers, send congestion-window clamp of 100 packets, receive window of 40, and 10 ms timeout replies.
- `bpf_setsockopt(..., TCP_BPF_SNDCWND_CLAMP, ...)` applies the cwnd clamp on established callbacks.
- `SEC("sockops")` marks the single entry point; `char _license[] SEC("license") = "GPL"` enables GPL-only helpers.
- `skops->op`, address fields, and port fields gate when the program replies with a value or applies socket options.

## Control Flow
- The hook filters to IPv6 peers whose first 5.5 address bytes match.
- Timeout-init and receive-window operations return constants; connect and established operations apply socket options.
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
