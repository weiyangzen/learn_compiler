# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_sock.c

## Purpose
This file verifies socket-pointer typing, field access rules, reference ownership, socket-map interactions, and packet-pointer invalidation across helpers, kfuncs, subprogram calls, and tail calls. It is a broad regression suite for verifier handling of `skb->sk`, full sockets, TCP sockets, XDP sockets, socket storage, and reuseport selection.

## Important APIs/Data Structures
The file defines maps for `BPF_MAP_TYPE_REUSEPORT_SOCKARRAY`, `BPF_MAP_TYPE_SOCKHASH`, `BPF_MAP_TYPE_SOCKMAP`, `BPF_MAP_TYPE_XSKMAP`, `BPF_MAP_TYPE_SK_STORAGE`, and a `BPF_MAP_TYPE_PROG_ARRAY` jump table. It uses `struct val` with `bpf_spin_lock`, `struct bpf_sock`, `struct bpf_tcp_sock`, `struct bpf_xdp_sock`, and context types such as `__sk_buff` and `xdp_md`. Important helpers include `bpf_sk_fullsock`, `bpf_tcp_sock`, `bpf_sk_release`, `bpf_sk_storage_get`, `bpf_map_lookup_elem`, `bpf_sk_select_reuseport`, `bpf_skc_to_*`, `bpf_skb_pull_data`, `bpf_xdp_pull_data`, and `bpf_tail_call_static`.

## Control Flow
Early naked assembly tests load `skb->sk`, enforce or omit NULL checks, convert to fullsock or tcp_sock pointers, and read permitted or forbidden fields with different widths. Reference tests call socket lookup helpers and either release or intentionally leak references. Storage and map tests validate helper argument types for socket storage, xskmap queue access, sockmap/sockhash lookup ownership, and reuseport selection. The C subprogram section checks that packet pointers validated before `bpf_skb_pull_data`, `bpf_xdp_pull_data`, packet-changing kfuncs, or subprogram tail calls are invalidated before later writes; direct non-returning tail calls are treated differently.

## Dependencies
The file depends on `vmlinux.h`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h` for BTF types, helper prototypes, return-code constants, and verifier annotations. It also depends on program-type-specific context access rules for cgroup/skb, tc, xdp, sk_skb, sk_reuseport, cgroup/post_bind, and cgroup/sock_create.

## Integration Points
It integrates with many BPF verifier subsystems: socket pointer refinement, trusted/reference pointer release tracking, map-type helper restrictions, socket storage argument validation, packet data invalidation, and tail-call semantics. The test object is loaded by the selftest verifier harness and individual sections are expected to pass or fail independently.

## Risks
The file is sensitive to BTF layout offsets and to evolving socket helper access policies. Some field-width checks preserve backward compatibility, so tightening access rules can break intended accepts. Packet invalidation tests depend on verifier recognition of global/static subprogram side effects and may need updates when new helpers or kfunc semantics change.

## Test/Build Signals
Expected signals include verifier errors such as `invalid mem access 'sock_common_or_null'`, `invalid sock access`, `Unreleased reference`, and `R1 must be referenced when passed to release function`, along with successes for correctly NULL-checked field reads and reference releases. C tests should reject unsafe packet writes after invalidating calls while accepting direct tail-call behavior because the call does not return.
