# Research: sources/linux/tools/testing/selftests/bpf/progs/bind6_prog.c

## Purpose
Implements cgroup bind selftest programs for IPv6 sockets. It rewrites or denies bind attempts and checks bind-related socket options so the harness can verify cgroup/bind hook behavior.

## Important APIs/Data Structures
Sections: `cgroup/bind6`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `bind_to_device`, `bind_reuseport`, `misc_opts`, `bind_v6_prog`, `bind_v6_deny_prog`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `bpf_sock_addr`, `bpf_sock`. Helper/kfunc calls observed: `bpf_getsockopt`, `bpf_htonl`, `bpf_htons`, `bpf_setsockopt`.

## Control Flow
The cgroup bind entrypoint inspects the requested sockaddr, optionally updates address/port fields, then calls helper routines that set or validate `SO_BINDTODEVICE`, `SO_REUSEPORT`, and related options. Deny variants return failure to test enforcement paths.

## Dependencies
Includes: `string.h`, `linux/stddef.h`, `linux/bpf.h`, `linux/in.h`, `linux/in6.h`, `linux/if.h`, `errno.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `bind_prog.h`. Defined macros: `SERV6_IP_0`, `SERV6_IP_1`, `SERV6_IP_2`, `SERV6_IP_3`, `SERV6_PORT`, `SERV6_REWRITE_IP_0`, `SERV6_REWRITE_IP_1`, `SERV6_REWRITE_IP_2`, `SERV6_REWRITE_IP_3`, `SERV6_REWRITE_PORT`, `IFNAMSIZ`. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Loaded by cgroup socket bind tests and attached to a test cgroup. User-space opens sockets, performs bind calls, and checks rewritten sockaddrs, denied binds, and socket-option side effects.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `cgroup/bind6`, `license`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
