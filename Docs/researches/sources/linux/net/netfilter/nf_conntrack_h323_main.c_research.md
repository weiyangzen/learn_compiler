# Research: sources/linux/net/netfilter/nf_conntrack_h323_main.c

## Purpose
`nf_conntrack_h323_main.c` implements the H.323 conntrack helper. It tracks H.323 signaling and dynamically creates expectations for related H.245, RTP/RTCP, T.120, Q.931, and RAS flows so they can be accepted and optionally NAT-rewritten as part of the same call.

The file covers three protocol layers:
- H.245 over TCP TPKT, for logical channel setup and media address discovery.
- Q.931/H.225 over TCP TPKT, for call signaling, embedded H.245 control, fast-start channels, H.245 addresses, and call forwarding.
- RAS over UDP, for gatekeeper discovery, registration, admission, location, and related Q.931/RAS expectations.

## Important APIs/Data Structures
- Module parameters: `default_rrq_ttl`, `gkrouted_only`, and `callforward_filter` tune RRQ lifetime, gatekeeper-routed Q.931 acceptance, and call-forwarding expectation filtering.
- `nfct_h323_nat_hook` is an exported RCU pointer to `struct nfct_h323_nat_hooks`; NAT modules plug in payload rewriting and expectation NAT callbacks through this hook.
- `nf_h323_lock` and global `h323_buffer` serialize decoding because the helper uses shared packet-copy storage and static decoded-message objects in the help functions.
- `struct nf_ct_h323_master`, reached via `nfct_help_data(ct)`, stores helper-private state such as partial TPKT lengths, discovered signaling ports, and registration timeout.
- `get_tpkt_data()` walks TCP payload TPKT records, handles split TPKT headers seen from NetMeeting, bounds payloads to `H323_MAX_SIZE`, and returns H.245/Q.931 payload offsets for parsing and NAT rewriting.
- `get_h245_addr()` and exported `get_h225_addr()` extract IPv4/IPv6 address and port fields from decoded ASN.1 transport-address structures.
- Expectation policies are declared for H.245, Q.931, and RAS helpers with bounded `max_expected` and timeout values.
- Registered helpers are `nf_conntrack_helper_h245`, `nf_conntrack_helper_q931[]` for IPv4/IPv6 TCP port `Q931_PORT`, and `nf_conntrack_helper_ras[]` for IPv4/IPv6 UDP port `RAS_PORT`.

## Control Flow
- Module initialization allocates `h323_buffer`, checks helper private-data size, and registers H.245, Q.931, and RAS helpers. Exit unregisters those helpers and frees the buffer.
- H.245 path: `h245_help()` only inspects established flows, locks `nf_h323_lock`, iterates TPKT records with `get_tpkt_data()`, decodes `MultimediaSystemControlMessage`, and passes it to `process_h245()`. Requests for `openLogicalChannel` and responses for `openLogicalChannelAck` are inspected for H.2250 channel parameters. `expect_rtp_rtcp()` creates paired UDP expectations for RTP and RTCP; `expect_t120()` creates a permanent TCP expectation for T.120 separate-stack channels.
- Q.931 path: `q931_help()` follows the same established-flow and TPKT loop pattern, decodes `Q931`, and dispatches through `process_q931()`. Setup, CallProceeding, Connect, Alerting, Facility, and Progress messages can create H.245 expectations and process fast-start embedded H.245 OpenLogicalChannel data. Facility messages with `callForwarded` can create an expectation for a second call leg.
- RAS path: `ras_help()` copies UDP payload, decodes `RasMessage`, and dispatches in `process_ras()`. GRQ/GCF can rewrite or expect RAS registration flows; RRQ/RCF manage Q.931 expectations and registration TTL; URQ clears expectations and shortens timeout; ARQ/ACF/LRQ/LCF/IRR create or rewrite call-signaling and RAS addresses.
- NAT integration is conditional in each expectation path. If the NAT hook exists, the connection is IPv4, and `IPS_NAT_MASK` is set, the helper calls the NAT hook to rewrite payload addresses and set up NAT-aware expectations. Otherwise it calls `nf_ct_expect_related()` directly.

## Dependencies
- Conntrack core, tuple, expectation, helper, zone, and event APIs from netfilter headers.
- H.323 generated types and decoders from `linux/netfilter/nf_conntrack_h323.h` and the generated type table file.
- Routing helpers (`nf_ip_route`, `nf_ip6_route`) are used by `callforward_do_filter()` to decide whether call-forwarding targets are on the same side.
- NAT helper implementation is intentionally external through the exported `nfct_h323_nat_hook`.

## Integration Points
- Registers named helpers `H.245`, `Q.931`, and `RAS`, and advertises module aliases for automatic helper loading.
- Assigns child helpers into expectations with `exp->assign_helper`, so expected Q.931/H.245/RAS flows continue protocol-aware tracking.
- Exports `nfct_h323_nat_hook` for NAT modules and `get_h225_addr()` for related H.323 NAT/helper code.
- Emits helper logs through `nf_ct_helper_log()` only when a parsed message cannot be processed and the packet is dropped.

## Risks
- The decoder objects and packet buffer are shared static storage; missing `nf_h323_lock` coverage around any future decode path would create data races.
- Decoding errors are accepted rather than dropped, which preserves compatibility but means malformed signaling can bypass expectation creation and NAT rewriting.
- NAT paths are IPv4-only in this helper; IPv6 H.323 tracking works for conntrack expectations but not payload NAT rewriting here.
- Address validation relies on decoded payload addresses matching tuple endpoints for most media expectations. Incorrect or evasive payloads may be ignored rather than rejected.
- Call-forwarding filtering depends on route lookups and interface/nexthop comparison, so unusual routing policy can change whether a second call-leg expectation is created.
- Permanent expectations for Q.931 and T.120 must be balanced by timeout and unregister cleanup; regressions can leave broad related-flow windows.

## Test/Build Signals
- The file uses `NF_CT_HELPER_BUILD_BUG_ON(sizeof(struct nf_ct_h323_master))`, so helper private data must fit the conntrack helper extension contract.
- Compile coverage requires H.323 ASN.1 decoder symbols and generated structs/enums from the H.323 conntrack header/type table.
- Useful runtime signals include module load/unload, helper registration failures, debug logs such as `nf_ct_h245`, `nf_ct_q931`, and `nf_ct_ras`, and expectation creation for RTP/RTCP/H.245/Q.931/RAS after representative H.323 call setup.
- NAT-sensitive tests should exercise IPv4 NAT with the external H.323 NAT hook loaded and verify payload address rewriting as well as expectation tuples.
