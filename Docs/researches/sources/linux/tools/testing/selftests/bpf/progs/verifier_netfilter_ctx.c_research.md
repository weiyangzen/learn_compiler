# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_netfilter_ctx.c

## Purpose
This file verifies context access rules for the BPF netfilter program type. It rejects undersized, out-of-range, and write accesses while accepting a realistic read-only path that inspects skb data and netfilter hook state.

## Important APIs/Data Structures
The source uses `SEC("netfilter")`, `struct bpf_nf_ctx`, `struct nf_hook_state`, `struct __sk_buff`, `struct iphdr`, `struct tcphdr`, and `struct bpf_dynptr`. Helpers include `bpf_dynptr_from_skb`, `bpf_dynptr_slice`, and `bpf_htons`.

## Control Flow
The first four naked programs attempt invalid context reads or writes: too-small loads from `state` or `skb`, access past the context end, and direct writes. The fifth C program reads `ctx->state` then writes through the returned `nf_hook_state`, expecting a read-only violation. The valid program reads skb length, creates a dynptr, slices IP and TCP headers, checks protocol family, and returns `NF_ACCEPT` or `NF_DROP` based on destination port 22.

## Dependencies
The test depends on netfilter BPF context metadata, dynptr helper support for skb data, BTF layouts from `vmlinux.h`, and verifier read-only enforcement for context-derived kernel pointers.

## Integration Points
It integrates with netfilter program loading and dynptr packet parsing. The valid program is a realistic integration case for ctx-to-skb and ctx-to-state access rather than a pure assembly-only fixture.

## Risks
Kernel layout or netfilter context policy changes can alter offsets and expected messages. The valid parser depends on TCP/IP header layout assumptions and helper availability, though it is primarily a verifier access test.

## Test/Build Signals
Expected failures report `invalid bpf_context access` or `only read is supported`. The valid parser should load successfully, with unprivileged behavior annotated as failure where applicable, and return only `NF_ACCEPT` or `NF_DROP`.
