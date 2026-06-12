# Research: sources/linux/net/ipv4/bpf_tcp_ca.c

## Purpose
This file enables BPF `struct_ops` implementations of `struct tcp_congestion_ops`. It teaches the BPF verifier which TCP congestion-control callbacks, fields, helpers, and kfuncs are available, then registers BPF-backed congestion-control algorithms with the TCP congestion-control core.

## Important APIs and Data Structures
- `bpf_tcp_congestion_ops` is the `struct bpf_struct_ops` descriptor for `"tcp_congestion_ops"`.
- `bpf_tcp_ca_init()` discovers BTF IDs for `sock`, `tcp_sock`, and `tcp_congestion_ops`.
- `bpf_tcp_ca_is_valid_access()` promotes safe `struct sock *` BTF context access to `struct tcp_sock *` for BPF programs.
- `bpf_tcp_ca_btf_struct_access()` restricts writable TCP fields to a small allowlist such as pacing rate/status, `icsk_ca_priv`, ACK pending state, `snd_cwnd`, `snd_ssthresh`, ECN flags, and app-limited state.
- `bpf_tcp_ca_get_func_proto()` exposes selected helpers including `bpf_tcp_send_ack`, sk storage, get/set sockopt outside release, and coarse time.
- `bpf_tcp_ca_check_kfunc_ids` exposes selected TCP Reno and congestion-avoidance kfuncs.
- `__bpf_ops_tcp_congestion_ops` provides CFI stubs for all supported callback slots.

## Control Flow
At late init, `bpf_tcp_ca_kfunc_init()` registers the allowed kfunc set and then registers the BPF struct-ops type. When a BPF TCP congestion-control object is loaded, `init_member` validates user-provided `flags` and `name`. Registration, unregistration, update, and validation delegate to TCP core functions. During verifier analysis, access callbacks enforce context and write restrictions, and helper lookup varies by callback offset so `release()` cannot call get/set sockopt.

## Dependencies
The file depends on BPF verifier, BTF, BPF struct_ops, TCP congestion-control core, TCP socket structures, BPF sk storage, and selected TCP kfunc symbols. The IPv4 Makefile compiles it only with `CONFIG_BPF_SYSCALL` and `CONFIG_BPF_JIT=y`.

## Integration Points
The registered struct-ops type lets userspace load BPF programs that implement TCP congestion-control callbacks and register them like kernel algorithms. TCP core calls the resulting `tcp_congestion_ops` callbacks during connection operation.

## Risks
Verifier allowlists are a security and stability boundary; expanding write access or helper availability can expose unsafe TCP state mutation. BTF field offsets must match the kernel build. Disallowing sockopt helpers in `release()` avoids allocation and lifecycle surprises. Callback CFI stubs returning zero/no-op are placeholders; actual behavior depends on BPF program attachment for required operations.

## Test and Build Signals
Build signals include BTF availability, BPF syscall/JIT configuration, and successful `late_initcall()` registration. Runtime tests should load a BPF `tcp_congestion_ops` object, verify rejected invalid names/flags/field writes, exercise allowed kfunc/helper use, register/update/unregister algorithms, and run TCP flows using the BPF congestion-control algorithm.
