# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_ls_attach_cgroup.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, .maps, cgroup/connect6, sockops, fexit/inet_stream_connect`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `cgroup/connect6`, `sockops`, `fexit/inet_stream_connect`. Maps/data: `socket_cookies` (BPF_MAP_TYPE_CGRP_STORAGE, key int, value struct socket_cookie). Functions/callbacks: `set_cookie`, `update_cookie_sockops`; BPF_PROG-style wrappers: 1. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `socket_cookie`, `bpf_sock_addr`, `tcp_sock`, `bpf_sock`, `bpf_sock_ops`, `socket`, `sockaddr`. Helper/kfunc calls observed: `bpf_cgrp_storage_get`, `bpf_get_socket_cookie`, `bpf_skc_to_tcp_sock`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_tracing_net.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `cgroup/connect6`, `sockops`, `fexit/inet_stream_connect`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
