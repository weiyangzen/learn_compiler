# Research: sources/linux/net/core/lwt_bpf.c

## Purpose
`lwt_bpf.c` implements BPF-backed lightweight tunnel encapsulation operations. It lets routes attach BPF programs for LWT input, output, and xmit hooks, runs those programs on skbs, supports reroute/drop/redirect outcomes where legal, serializes state to netlink, compares state, and provides IP encapsulation support for BPF helpers.

## Important APIs/Data Structures
Internal state is `struct bpf_lwt_prog`, holding a `struct bpf_prog *` and optional name, and `struct bpf_lwt`, holding input, output, xmit programs plus address family. `bpf_lwt_lwtunnel()` maps `struct lwtunnel_state->data` to `struct bpf_lwt`.

The registered `struct lwtunnel_encap_ops bpf_encap_ops` supplies `build_state`, `destroy_state`, `input`, `output`, `xmit`, `fill_encap`, `get_encap_size`, and `cmp_encap`. The externally visible helper in this file is `bpf_lwt_push_ip_encap()`.

Netlink parsing uses `bpf_prog_policy` for per-program FD/name pairs and `bpf_nl_policy` for `LWT_BPF_IN`, `LWT_BPF_OUT`, `LWT_BPF_XMIT`, and `LWT_BPF_XMIT_HEADROOM`.

## Control Flow
`bpf_build_state()` validates AF_INET/AF_INET6, parses nested attributes, requires at least one hook, allocates LWT state, parses each supplied program by FD and expected BPF program type, sets redirect flags, validates optional xmit headroom, and returns the new state. Destroy drops BPF program references and frees names.

Runtime hooks call `run_lwt_bpf()`, which disables bottom halves, sets BPF net context, computes data pointers, runs the program, and interprets return codes. `BPF_OK` continues, `BPF_LWT_REROUTE` triggers reroute in input/xmit paths, `BPF_REDIRECT` is allowed only for xmit and performs `skb_do_redirect()`, and drops or illegal returns free the skb with errors.

Input reroute recomputes IPv4 or IPv6 input routing and calls `dst_input()`. Xmit reroute builds a new route based on skb protocol, mark, uid, flow fields, and output interface, updates headroom for the new dst, swaps the skb dst, and calls `dst_output()`. `bpf_lwt_push_ip_encap()` validates and pushes IPv4/IPv6 encapsulation headers, adjusts inner headers and checksums, clears the hash, sets skb protocol, and updates GSO metadata for supported tunnel types.

## Dependencies
The file depends on BPF program APIs, skb data pointer helpers, lwtunnel registration, IPv4/IPv6 routing, dst input/output, GRE/UDP/IP tunnel header knowledge, GSO metadata, netlink attributes, module initcalls, and bottom-half protection for BPF redirect state.

## Integration Points
`lwtunnel.c` dispatches route LWT operations to `bpf_encap_ops` after `bpf_lwt_init()` registers the BPF encap type. BPF programs of types `BPF_PROG_TYPE_LWT_IN`, `BPF_PROG_TYPE_LWT_OUT`, and `BPF_PROG_TYPE_LWT_XMIT` are attached through netlink route attributes. The encapsulation helper connects BPF header manipulation to skb/GSO state expected by later output paths.

## Risks
Return-code handling is strict; allowing redirect in input/output would violate assumptions and is converted to OK with a warning. Reroute paths free skbs on error, so callers must not touch them afterward. `bpf_parse_prog()` can leak the duplicated name if `bpf_prog_get_type()` fails unless destroy-state cleanup reaches it through the error path. GSO encapsulation only supports TCP GSO for nuanced protocols; unsupported GSO returns errors. Header length, headroom, checksum, and protocol validation are security-sensitive because BPF supplies header bytes.

## Test/Build Signals
`subsys_initcall(bpf_lwt_init)` registers the encap ops at boot/module init. Validation should cover netlink parsing failures, wrong program types, state fill/compare, input/output/xmit OK paths, drop paths, illegal return values, xmit redirect, IPv4/IPv6 reroute, headroom limits, `bpf_lwt_push_ip_encap()` for GRE/UDP/IPIP/IP6 tunnels, and GSO updates. Build coverage must include BPF and IPv6-enabled and disabled configurations.
