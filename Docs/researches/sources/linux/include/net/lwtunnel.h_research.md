# Research: sources/linux/include/net/lwtunnel.h

## Purpose
This header defines the lightweight tunnel state and operation interface used by routing code to attach encapsulation behavior to destination entries. It supports optional build-time lightweight tunnel functionality and provides no-op or `-EOPNOTSUPP` stubs when disabled.

## Important APIs/data structures
- Hash sizing constants are `LWTUNNEL_HASH_BITS` and `LWTUNNEL_HASH_SIZE`.
- State flags are `LWTUNNEL_STATE_OUTPUT_REDIRECT`, `LWTUNNEL_STATE_INPUT_REDIRECT`, and `LWTUNNEL_STATE_XMIT_REDIRECT`.
- Xmit return values include `LWTUNNEL_XMIT_DONE` and `LWTUNNEL_XMIT_CONTINUE`, with CONTINUE separated from netdevice return codes.
- `struct lwtunnel_state` stores encapsulation type, flags, required headroom, refcount, original dst output/input callbacks, RCU head, and flexible private data.
- `struct lwtunnel_encap_ops` registers per-encapsulation callbacks for build/destroy, output/input, netlink fill/size/compare, xmit, and module ownership.
- Enabled-configuration APIs include refcount helpers, redirect tests, headroom calculation, encap ops registration, validation, state build/fill/size/alloc/compare, output/input/xmit dispatch, BPF IP encap push, and `lwtunnel_set_redirect`.
- Disabled-configuration stubs preserve call sites while returning false, zero, NULL, or `-EOPNOTSUPP` as appropriate.

## Control flow
When lightweight tunnels are enabled, encapsulation modules register `lwtunnel_encap_ops`. Route construction validates netlink attributes, builds an `lwtunnel_state`, stores it on a destination, and calls `lwtunnel_set_redirect` to replace dst output/input callbacks when the state requests redirect. Packet output/input/xmit then dispatches to the registered encapsulation ops, while state references are acquired and released with atomic refcount helpers and final freeing through RCU-aware cleanup.

## Dependencies
The header depends on UAPI lwtunnel definitions, netdevice and skb types, route/dst structures, netlink attributes and extack, module ownership, atomic refcounts, static keys for netfilter hook enablement, and optional `CONFIG_LWTUNNEL`.

## Integration points
Routing code uses `lwtunnel_build_state`, `lwtunnel_fill_encap`, `lwtunnel_get_encap_size`, `lwtunnel_cmp_encap`, and `lwtunnel_set_redirect` when constructing and comparing routes. Encapsulation implementations integrate by registering `struct lwtunnel_encap_ops`. BPF integration uses `bpf_lwt_push_ip_encap`. Module aliases use `MODULE_ALIAS_RTNL_LWT`.

## Risks
Redirect installation overwrites `dst_entry` input/output callbacks while preserving originals in the state; incorrect flag use can bypass normal routing behavior or recurse unexpectedly. Headroom calculation only returns nonzero for xmit/output redirect states and when the stored headroom is below MTU, so callers must understand that it is not a generic encapsulation size query. Disabled stubs can hide missing `CONFIG_LWTUNNEL` until runtime operations return unsupported.

## Test/build signals
Build signals should cover both `CONFIG_LWTUNNEL=y` and disabled builds. Runtime signals include encap ops registration/removal, invalid encap type extack messages, state allocation/free reference balance, output/input/xmit redirect paths, original callback preservation, netlink fill/size/compare behavior, BPF encap push, and disabled-config `-EOPNOTSUPP` handling.
