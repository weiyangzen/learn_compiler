# Research: sources/linux/net/ipv6/seg6.c

## Purpose

`seg6.c` is the SRv6 core control and validation file. It validates Segment Routing Headers, locates SRHs in packets, marks ICMP-invoking packets that carry SRH information, manages per-network-namespace SRv6 state, exposes generic netlink commands for tunnel source and HMAC keys, and initializes or tears down the SRv6 tunnel and local processing submodules.

This file is the coordinator for SRv6 feature registration rather than the packet encapsulation implementation. Encapsulation lives in `seg6_iptunnel.c`, while HMAC cryptographic operations live in `seg6_hmac.c`.

## Important APIs and Data Structures

- `seg6_validate_srh()` validates an `struct ipv6_sr_hdr` length, type, segment indexes, reduced-header allowance, and TLV layout.
- `seg6_get_srh()` finds the IPv6 routing header in an skb, pulls enough data into the linear area, validates it, and returns an SRH pointer.
- `seg6_icmp_srh()` inspects the IPv6 packet embedded in an ICMP error and records SRH offset metadata in `struct inet6_skb_parm`.
- `struct seg6_pernet_data` is allocated per netns and contains at least a mutex, RCU-protected tunnel source pointer, and HMAC info table initialized through `seg6_hmac_net_init()`.
- `seg6_genl_policy` describes generic netlink attributes for destination/tunnel source, HMAC key id, secret, secret length, algorithm id, and nested HMAC info.
- Generic netlink handlers include `seg6_genl_sethmac()`, `seg6_genl_set_tunsrc()`, `seg6_genl_get_tunsrc()`, and HMAC dump callbacks.
- `seg6_genl_family` registers the `SEG6_GENL_NAME` family and commands.
- `seg6_init()` and `seg6_exit()` register pernet state, generic netlink, SRv6 iptunnel ops, and SRv6 local behavior.

## Control Flow

SRH validation starts in `seg6_validate_srh()`. It requires SRH type 4, checks that `(hdrlen + 1) << 3` equals the supplied byte length, validates `segments_left` against `first_segment` differently for reduced and full headers, calculates the TLV start after the segment list, and walks each TLV by `type/len` until the trailing region is exhausted. Any truncation, negative trailing length, or malformed TLV length fails validation.

`seg6_get_srh()` searches for an IPv6 routing header with `ipv6_find_hdr()`, pulls the fixed SRH and then the full SRH length with `pskb_may_pull()`, reloads the pointer after pull operations, and calls `seg6_validate_srh(..., reduced = true)`. The reduced flag allows a reduced encapsulation header where `segments_left` can be `first_segment + 1`.

`seg6_icmp_srh()` temporarily resets the skb network header to the packet embedded inside an ICMP message, reuses `seg6_get_srh()`, and if an SRH is found, sets `IP6SKB_SEG6` plus the SRH offset in the skb control block. It restores the original network header before returning.

Generic netlink HMAC configuration is enabled only with `CONFIG_IPV6_SEG6_HMAC`. `seg6_genl_sethmac()` validates key id, secret length, algorithm id, optional delete semantics (`slen == 0`), and secret presence. Under the per-net mutex it deletes any old key, allocates `seg6_hmac_info`, copies the secret, records metadata, and inserts through `seg6_hmac_info_add()`. Without HMAC support, this command returns `-ENOTSUPP`.

Tunnel source configuration uses `seg6_genl_set_tunsrc()` and `seg6_genl_get_tunsrc()`. Set allocates a new `in6_addr`, swaps it into `sdata->tun_src` with RCU assignment under the per-net mutex, waits with `synchronize_net()`, and frees the old address. Get creates a generic netlink reply and copies the current RCU-protected source address.

HMAC dumps use an `rhashtable_iter` stored in `netlink_callback->args[0]`, enter and exit the per-net HMAC hashtable walk in start/done callbacks, and emit one generic netlink message per key.

Initialization with `seg6_init()` registers pernet state first, then generic netlink, then SRv6 iptunnel ops, then SRv6 local processing. Each failure label unwinds prior registrations. `seg6_exit()` unwinds in reverse order.

## Dependencies

The file depends on IPv6 packet helpers, generic netlink, `linux/seg6.h`, `linux/seg6_genl.h`, `net/seg6.h`, and `net/seg6_hmac.h`. It delegates HMAC storage and computation to `seg6_hmac.c` APIs. It also calls `seg6_iptunnel_init()` / `seg6_iptunnel_exit()` and `seg6_local_init()` / `seg6_local_exit()`, which are external to this file.

Compile-time behavior depends on `CONFIG_IPV6_SEG6_HMAC`; without it, HMAC set and dump operations are present but unsupported.

## Integration Points

- Packet parsing: `seg6_get_srh()` is a reusable SRH locator/validator for SRv6 packet paths.
- ICMP handling: `seg6_icmp_srh()` allows ICMP error processing to identify the original destination in an SRH-bearing packet.
- SRv6 tunnel source selection: `seg6_iptunnel.c` reads `seg6_pernet(net)->tun_src` when route-specific tunnel source is unset.
- HMAC management: generic netlink handlers call `seg6_hmac_info_lookup()`, `seg6_hmac_info_add()`, `seg6_hmac_info_del()`, and per-net HMAC init/exit.
- Userspace control: generic netlink commands require admin permission for setting/dumping HMAC keys and setting/getting tunnel source.
- Module setup: SRv6 iptunnel and local behavior depend on successful `seg6_init()` sequencing.

## Risks

- `seg6_get_srh()` returns a pointer into skb data that can be invalidated by later skb pull/expand operations. Callers must not retain it across skb mutations.
- SRH validation is length-sensitive and uses header units rather than raw bytes in several places. Any changes to TLV or reduced-header rules must keep the byte/unit conversions consistent.
- Tunnel source replacement uses RCU plus `synchronize_net()`. Removing that synchronization can expose freed source addresses to encapsulation paths.
- HMAC generic netlink exposes secret material in dump responses via `__seg6_hmac_fill_info()`. This is intentional in this file but security-sensitive and gated by admin permissions.
- `parallel_ops = true` means generic netlink commands can run concurrently; correctness relies on per-net mutexes for mutation and rhashtable/RCU behavior for lookup and dump.
- Failure unwinding in `seg6_init()` must stay aligned with initialization order to avoid leaked generic netlink families or tunnel ops.

## Test/Build Signals

- SRH validation tests should cover wrong type, mismatched `hdrlen`, invalid `segments_left`, invalid `first_segment`, reduced and non-reduced cases, truncated TLVs, and well-formed TLV chains.
- Packet parsing tests should cover non-linear skbs where `pskb_may_pull()` is required and ICMP-invoking packets where the network header is temporarily adjusted.
- Generic netlink tests should cover set/get tunnel source, HMAC add/update/delete, unsupported HMAC behavior when the config is disabled, HMAC dump iteration, and admin permission enforcement.
- Namespace tests should verify per-net allocation, default all-zero tunnel source, HMAC table initialization, and cleanup with no dangling RCU pointer.
- Initialization tests should cover failure injection at pernet, generic netlink, iptunnel, and local-init stages to validate cleanup labels.
