# Research: sources/linux/net/mptcp/bpf.c

## Purpose

`bpf.c` exposes a small BPF-facing MPTCP helper and registers a BTF fmod_ret kfunc ID set related to socket protocol updates.

## Important APIs/Data Structures

- `bpf_mptcp_sock_from_subflow()` converts a TCP subflow socket to its owning `struct mptcp_sock` when the socket is full, TCP, and MPTCP.
- `BTF_SET8_START/END(bpf_mptcp_fmodret_ids)` declares the fmod_ret target set containing `update_socket_protocol`.
- `bpf_mptcp_fmodret_set` wraps the BTF set for registration.
- `bpf_mptcp_kfunc_init()` registers the set at `late_initcall` time.

## Control Flow

The helper checks the input `struct sock` for non-null, full-socket, TCP, and MPTCP conditions. If all pass, it retrieves the MPTCP connection from the subflow context and returns `mptcp_sk()` for that connection; otherwise it returns `NULL`. Late init registers the BTF fmod_ret ID set with the BPF core.

## Dependencies

This file depends on BPF/BTF kfunc infrastructure, `protocol.h` for MPTCP socket/subflow helpers, socket type predicates, and the existence of `update_socket_protocol` as a BTF-visible function.

## Integration Points

The Makefile builds this file when `CONFIG_BPF_SYSCALL` is enabled. BPF programs can use the exposed conversion helper to reason about MPTCP connection context from TCP subflows, and the registered fmod_ret set enables BPF return-value modification for the declared function.

## Risks

The helper assumes `sk_is_mptcp()` and `mptcp_subflow_ctx()` agree on socket state; incorrect use on non-subflow sockets must return `NULL`. Registration failure from `register_btf_fmodret_id_set()` would make the BPF hook unavailable. BTF symbol or signature drift can break kfunc registration.

## Test/Build Signals

Build with `CONFIG_BPF_SYSCALL` and MPTCP enabled. Runtime signals include successful late init registration, BPF verifier acceptance for allowed fmod_ret usage, and helper behavior returning an MPTCP socket for valid subflow sockets and `NULL` for non-MPTCP TCP sockets.
