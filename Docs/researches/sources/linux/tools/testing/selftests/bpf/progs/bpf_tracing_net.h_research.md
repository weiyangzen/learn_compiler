# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_tracing_net.h

## Purpose
Provides shared definitions used by nearby BPF selftest programs. It centralizes macros, constants, inline helpers, or local type shims so individual BPF objects can compile against stable test-facing names.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `before`, `inet_csk`, `inet_csk_ca`, `tcp_sk`, `tcp_in_slow_start`, `tcp_is_cwnd_limited`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `inet_connection_sock`, `sock`, `tcp_sock`. Helper/kfunc calls observed: `bpf_jiffies64`.

## Control Flow
Execution enters through the declared BPF sections and flows through `before`, `inet_csk`, `inet_csk_ca`, `tcp_sk`, `tcp_in_slow_start`, `tcp_is_cwnd_limited`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_core_read.h`. Defined macros: `__BPF_TRACING_NET_H__`, `AF_INET`, `AF_INET6`, `SOL_SOCKET`, `SO_REUSEADDR`, `SO_SNDBUF`, `SO_RCVBUF`, `SO_KEEPALIVE`, `SO_PRIORITY`, `SO_REUSEPORT`, `SO_RCVLOWAT`, `SO_BINDTODEVICE`; plus 102 more. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
BPF object compilation plus the matching selftest subcase is the practical signal.
