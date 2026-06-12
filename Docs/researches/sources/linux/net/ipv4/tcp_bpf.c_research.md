# Research: sources/linux/net/ipv4/tcp_bpf.c

## Purpose
`tcp_bpf.c` adapts TCP sockets for BPF sockmap/skmsg operation. It redirects sendmsg data through BPF verdict programs, queues ingress data into psock message queues, swaps TCP protocol callbacks for BPF-aware variants, and restores or fixes protocol pointers when psock state is removed or sockets are cloned.

## Important APIs/data structures
- `tcp_eat_skb()` advances TCP receive accounting for consumed skb data unless the skb belongs to the BPF stream parser.
- `bpf_tcp_ingress()`, `tcp_bpf_push()`, and `tcp_bpf_sendmsg_redir()` move `struct sk_msg` data into ingress psock queues or out through TCP.
- `tcp_bpf_recvmsg_parser()` reads from parser-driven psock queues and maintains `copied_seq`.
- `tcp_bpf_recvmsg()` handles non-parser psock receive behavior and falls back to `tcp_recvmsg()`.
- `tcp_bpf_sendmsg()` builds `sk_msg` scatterlists from user iterators, runs BPF verdicts, handles corking, redirect, pass, and drop.
- `tcp_bpf_prots[TCP_BPF_NUM_PROTS][TCP_BPF_NUM_CFGS]` caches IPv4/IPv6 protocol operation tables for base, TX, RX, and TXRX configurations.
- `tcp_bpf_update_proto()` installs or restores the per-socket `struct proto`.

## Control flow
For transmit, `tcp_bpf_sendmsg()` gets the psock, locks the socket, copies user data into a temporary or corked `sk_msg`, and calls `tcp_bpf_send_verdict()`. Verdict handling either pushes bytes to TCP, redirects bytes to another socket with `tcp_bpf_sendmsg_redir()`, or drops and adjusts the user-visible copied count. For receive, parser sockets use `tcp_bpf_recvmsg_parser()` to drain psock message queues, wait for data, handle FIN markers, and update TCP receive accounting. Non-parser sockets use `tcp_bpf_recvmsg()` and fall back to TCP when the normal receive queue has data and psock ingress is empty. Protocol replacement is configured by `tcp_bpf_update_proto()`, which selects the correct protocol table based on address family and installed parser/verdict programs.

## Dependencies
The implementation depends on `linux/skmsg.h`, `linux/bpf.h`, TCP core send/receive helpers, sockmap psock APIs, TLS ULP checks, strparser support under `CONFIG_BPF_STREAM_PARSER`, and `CONFIG_BPF_SYSCALL` for most BPF callback replacement code. It also relies on low-level socket locking, memory accounting, scatterlist, page, and wait queue primitives.

## Integration points
The file sits between TCP, sockmap, skmsg, stream parser, and optional TLS ULP. `sock_replace_proto()` redirects socket operations to BPF-specific send/recv/ioctl/destroy/close callbacks. `tcp_bpf_strp_read_sock()` integrates the stream parser with `tcp_read_sock_noack()`. `tcp_bpf_clone()` prevents accepted children from inheriting BPF protocol callbacks when they do not inherit the psock state those callbacks require.

## Risks
The biggest risks are socket protocol pointer lifetime, lock ordering during redirect, memory accounting mismatches, and `copied_seq` correctness when parser and normal receive queues interact. IPv6 protocol tables are rebuilt lazily and require acquire/release ordering around `tcpv6_prot_saved`. Verdict paths that alter message size must keep user return values consistent, especially after BPF data mutation followed by `SK_DROP`.

## Test/build signals
Build coverage should include `CONFIG_BPF_SYSCALL`, IPv4, IPv6, and `CONFIG_BPF_STREAM_PARSER` combinations. Runtime signals include sockmap selftests for sendmsg pass/drop/redirect, parser receive, corked sk_msg operation, TLS coexistence, child accept cloning, and restore paths. Lockdep, KASAN, and memory pressure tests are useful because the file performs page references, socket memory charging, and protocol callback replacement.
