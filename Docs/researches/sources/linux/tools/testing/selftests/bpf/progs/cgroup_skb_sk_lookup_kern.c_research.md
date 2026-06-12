# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_skb_sk_lookup_kern.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, cgroup_skb/ingress`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `cgroup_skb/ingress`. Maps/data: no BPF map definition in this file. Functions/callbacks: `set_ip`, `set_tuple`, `is_allowed_peer_cg`, `ingress_lookup`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `g_serv_port`. Kernel/user visible structs or local type references: `in6_addr`, `bpf_sock_tuple`, `ipv6hdr`, `tcphdr`, `__sk_buff`, `bpf_sock`. Helper/kfunc calls observed: `bpf_htons`, `bpf_sk_ancestor_cgroup_id`, `bpf_sk_cgroup_id`, `bpf_sk_lookup_tcp`, `bpf_sk_release`, `bpf_skb_ancestor_cgroup_id`, `bpf_skb_cgroup_id`, `bpf_skb_load_bytes`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `linux/bpf.h`, `bpf/bpf_endian.h`, `bpf/bpf_helpers.h`, `linux/if_ether.h`, `linux/in.h`, `linux/in6.h`, `linux/ipv6.h`, `linux/tcp.h`, `sys/types.h`, `sys/socket.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `cgroup_skb/ingress`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
