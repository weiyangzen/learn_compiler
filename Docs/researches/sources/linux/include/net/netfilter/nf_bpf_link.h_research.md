# Research: sources/linux/include/net/netfilter/nf_bpf_link.h

## Purpose
This header defines the BPF link attachment point for netfilter hooks.

## Important APIs and Data Structures
`struct bpf_nf_ctx` carries a hook number and address family. `bpf_nf_link_attach()` attaches a BPF program using `bpf_attr`; when netfilter BPF links are disabled, an inline stub returns `-EOPNOTSUPP`.

## Control Flow
BPF syscall handling passes attributes and a program to `bpf_nf_link_attach()`, which creates a persistent link to a netfilter hook when supported. Disabled builds reject the request at compile-time stub level.

## Dependencies
It depends on BPF program/attribute types, errno values, and conditional `CONFIG_NETFILTER_BPF_LINK`.

## Integration Points
It integrates BPF link infrastructure with netfilter hook execution.

## Risks
Hook number and family validation must be strict. The enabled and disabled signatures must stay aligned so BPF core code compiles across configs.

## Test and Build Signals
Build signals include configs with and without `CONFIG_NETFILTER_BPF_LINK`. Runtime signals include successful BPF link attachment or `-EOPNOTSUPP` in unsupported builds.
