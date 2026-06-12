# Research: sources/linux/net/ipv4/fou_bpf.c

## Purpose
`fou_bpf.c` exposes unstable BPF kfunc helpers for configuring and reading Foo-over-UDP (FOU) or Generic UDP Encapsulation (GUE) metadata on `sk_buff` tunnel metadata. The file is intentionally narrow: it does not create sockets, send packets, or parse Generic Netlink requests. Instead, it lets TC classifier BPF programs set the `ip_tunnel_info.encap` fields used by collect-metadata IP tunnel devices and register those helpers with BTF for `BPF_PROG_TYPE_SCHED_CLS`.

## Important APIs and Data Structures
- `struct bpf_fou_encap` is the BPF-facing structure carrying UDP source and destination ports.
- `enum bpf_fou_encap_type` defines `FOU_BPF_ENCAP_FOU` and `FOU_BPF_ENCAP_GUE`.
- `bpf_skb_set_fou_encap(struct __sk_buff *skb_ctx, struct bpf_fou_encap *encap, int type)` validates tunnel metadata and writes `info->encap.type`, `flags`, `sport`, and `dport`.
- `bpf_skb_get_fou_encap(struct __sk_buff *skb_ctx, struct bpf_fou_encap *encap)` reads the current encapsulation ports from `skb_tunnel_info()`.
- `BTF_KFUNCS_START(fou_kfunc_set)` lists the exported kfuncs, and `register_fou_bpf()` registers them for scheduler-classifier BPF programs.

## Control Flow
The set helper casts BPF context to `struct sk_buff`, retrieves `struct ip_tunnel_info`, rejects missing `encap` or non-TX tunnel metadata, maps the requested FOU/GUE type to `TUNNEL_ENCAP_FOU` or `TUNNEL_ENCAP_GUE`, propagates checksum intent from `IP_TUNNEL_CSUM_BIT`, and stores the ports. Unknown type values clear the tunnel encapsulation type to `TUNNEL_ENCAP_NONE` but still return success after storing ports.

The get helper retrieves tunnel metadata and copies `info->encap.sport` and `info->encap.dport` into the BPF-provided structure. The registration path builds a BTF kfunc ID set and calls `register_btf_kfunc_id_set()` from `register_fou_bpf()`.

## Dependencies
- BPF/BTF headers provide `__bpf_kfunc`, BTF ID-set declarations, and registration.
- `<net/dst_metadata.h>` supplies `skb_tunnel_info()` and `struct ip_tunnel_info`.
- `<net/fou.h>` supplies tunnel encapsulation constants and FOU/GUE tunnel metadata definitions.
- Runtime use depends on a TC-BPF program running against an skb with tunnel metadata created by helpers such as `bpf_skb_set_tunnel_key()`.

## Integration Points
- `fou_core.c` calls `register_fou_bpf()` during module initialization, so this file's helpers become available only when the FOU module initializes successfully.
- IP tunnel transmit paths consume the metadata written here when collect-metadata mode is used.
- The helpers are scoped to `BPF_PROG_TYPE_SCHED_CLS`, so they integrate with TC hooks rather than socket or XDP programs.

## Risks
- The comments explicitly mark the interface as unstable, so BPF programs using these kfuncs must tolerate kernel-side compatibility breaks.
- `bpf_skb_set_fou_encap()` accepts unknown `type` values by setting `TUNNEL_ENCAP_NONE`; callers expecting an error for invalid type could silently produce unencapsulated tunnel metadata.
- The code assumes BPF verifier-side type and pointer constraints protect the `__sk_buff` context. The C-level null checks only cover `encap` and tunnel metadata.
- The helper sets `TUNNEL_ENCAP_FLAG_CSUM` with `|=` and does not clear preexisting checksum flags, so callers should ensure metadata is initialized when changing modes.

## Test and Build Signals
- Build coverage depends on FOU/BPF-related kernel configuration selecting this file with BTF kfunc support.
- A compile failure would likely surface around `register_btf_kfunc_id_set()`, BTF ID macros, or tunnel metadata symbols.
- Runtime validation should exercise TC-BPF programs that set tunnel keys, call `bpf_skb_set_fou_encap()` for both FOU and GUE, and verify that collect-metadata tunnel egress uses the configured UDP ports.
- Negative tests should cover missing tunnel metadata, null `encap`, and unknown encapsulation type behavior.
