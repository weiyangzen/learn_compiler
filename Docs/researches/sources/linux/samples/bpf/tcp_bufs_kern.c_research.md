# Research: sources/linux/samples/bpf/tcp_bufs_kern.c

## Purpose
- Sock_ops sample that sets the initial receive window and send/receive buffers for a test port.

## Important APIs/Data Structures
- `bpf_bufs()` uses a 1.5 MB buffer size and initial receive window of 40 packets.
- `bpf_setsockopt(..., SO_SNDBUF/SO_RCVBUF, ...)` applies buffer sizes on connect and passive-established callbacks.
- `SEC("sockops")` marks the single entry point; `char _license[] SEC("license") = "GPL"` enables GPL-only helpers.
- `skops->op`, address fields, and port fields gate when the program replies with a value or applies socket options.

## Control Flow
- The program only proceeds when either local or remote port is `55601`; other sockets get reply `-1`.
- `BPF_SOCK_OPS_RWND_INIT` returns the window value, connect/passive callbacks set buffers, and active-established is a no-op.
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
