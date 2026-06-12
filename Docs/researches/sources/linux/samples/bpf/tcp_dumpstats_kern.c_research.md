# Research: sources/linux/samples/bpf/tcp_dumpstats_kern.c

## Purpose
- Sock_ops sample that enables RTT callbacks and periodically requests TCP stat dumping via `bpf_sock_ops_cb_flags_set()` and `bpf_sock_ops_gen_cb()`.

## Important APIs/Data Structures
- `bpf_next_dump` is a hash map keyed by `struct bpf_sock_ops` cookie-like flow key and stores the next RTT sequence threshold.
- `bpf_dumpstats()` handles `BPF_SOCK_OPS_TCP_CONNECT_CB` by enabling `BPF_SOCK_OPS_RTT_CB_FLAG`.
- On `BPF_SOCK_OPS_RTT_CB`, it compares delivered sequence state and calls `bpf_sock_ops_gen_cb()` to request a stats callback.

## Control Flow
- Connect callbacks enable future RTT callbacks on the socket.
- RTT callbacks consult/update `bpf_next_dump` and request generated callbacks when sequence progress crosses the configured threshold.
- All other operations are ignored.

## Dependencies
- Depends on cgroup sock_ops attachment support and `struct bpf_sock_ops` fields provided by `<uapi/linux/bpf.h>`.
- Uses TCP/socket option constants from Linux UAPI headers and BPF helpers such as `bpf_setsockopt()`, `bpf_getsockopt()`, and `bpf_printk()`.
- Requires map support for the legacy `struct bpf_map_def` style `.maps` declaration.

## Integration Points
- The program is loaded as a `SEC("sockops")` BPF object and attached with a command such as `bpftool cgroup attach $cg sock_ops $prog`.
- Its only return channel is `skops->reply`, so user-visible behavior is observed through TCP option changes, kernel traces, or connection behavior.
- Integrates with TCP internal stats callback generation rather than directly changing socket options.

## Risks
- The flow key and threshold behavior are sample-specific and can generate noisy callbacks under high throughput.
- Map lifecycle is implicit in the loaded BPF object; stale or undersized maps can affect callback behavior.

## Test/Build Signals
- Build signal is successful compilation as a BPF object with GPL license metadata.
- Runtime signal is successful cgroup sock_ops attachment plus expected TCP behavior or `bpf_printk()` traces for handled operations.
- Runtime confirmation comes from generated TCP stats callbacks being emitted by the kernel for active flows.
