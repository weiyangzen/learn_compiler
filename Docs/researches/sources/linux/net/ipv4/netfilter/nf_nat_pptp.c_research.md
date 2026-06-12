# Research: sources/linux/net/ipv4/netfilter/nf_nat_pptp.c

## Purpose
This file implements the IPv4 Netfilter NAT helper hook set for PPTP control traffic and its related GRE data flows. PPTP embeds call IDs in TCP control messages and uses GRE keys derived from those call IDs, so ordinary address/port NAT is not enough; this helper rewrites PPTP call ID fields and adjusts conntrack expectations for the related GRE sessions.

## Important APIs and data structures
- `struct nf_nat_pptp_hook pptp_hooks` is the module's integration object. It supplies `.outbound`, `.inbound`, `.exp_gre`, and `.expectfn` callbacks through the global RCU pointer `nf_nat_pptp_hook`.
- `pptp_outbound_pkt()` handles PNS-to-PAC control messages, selecting call ID offsets inside `union pptp_ctrl_union` and rewriting them with `nf_nat_mangle_tcp_packet()`.
- `pptp_inbound_pkt()` handles PAC-to-PNS messages and rewrites peer call ID fields back to the NAT-visible PNS call ID.
- `pptp_exp_gre()` rewrites paired GRE expectations with original and translated call IDs.
- `pptp_nat_expected()` runs when a GRE expectation materializes as a new connection and installs source and destination NAT ranges with `nf_nat_setup_info()`.
- `struct nf_ct_pptp_master` stores conntrack PPTP call IDs, while `struct nf_nat_pptp` stores original NAT-side call IDs in the NAT extension.

## Control flow
Module load publishes `pptp_hooks` with `RCU_INIT_POINTER(nf_nat_pptp_hook, &pptp_hooks)`. The conntrack PPTP helper invokes these callbacks when parsing control messages. For outbound `PPTP_OUT_CALL_REQUEST`, the helper saves the original PNS call ID, substitutes the reply tuple's TCP destination port as a synthetic call ID, and rewrites the control payload. Other outbound messages that carry a call ID are rewritten to the current translated value; session management and echo messages are accepted unchanged.

Inbound control messages use the saved NAT PNS call ID as the replacement peer call ID. When the conntrack helper creates original/reply GRE expectations, `pptp_exp_gre()` rewrites GRE keys so related GRE flows match the translated control state. When a related GRE connection is accepted, `pptp_nat_expected()` removes the opposite stale expectation if present, then applies source and destination NAT ranges to map GRE peers and, for the appropriate direction, the saved GRE key.

## Dependencies
The helper depends on Netfilter NAT, NAT helper packet mangling, conntrack helpers, conntrack expectations, conntrack zones, GRE conntrack, and PPTP conntrack definitions. It assumes the PPTP conntrack helper has parsed valid control headers and supplied the relevant `struct PptpControlHeader` and `union pptp_ctrl_union` pointers.

## Integration points
The file does not register a conntrack helper by itself. Its public integration point is the global `nf_nat_pptp_hook` consumed by the PPTP conntrack helper. The module alias `MODULE_ALIAS_NF_NAT_HELPER("pptp")` lets module autoloading bind it to PPTP NAT helper requests.

## Risks
The source explicitly notes a design limitation: translated call IDs are derived from the TCP source port rather than a reserved unique tuple, which breaks multiple calls in one control session. Packet mangling depends on exact structure offsets and writable TCP payload data. Missing NAT extensions are treated as warnings and packet drops in active paths. GRE expectation synchronization is subtle because each direction has a corresponding expectation that may need to be removed before installing NAT.

## Test and build signals
Build coverage comes from compiling the `nf_nat_pptp` module with PPTP/GRE conntrack and NAT enabled. Runtime signals include successful module load/unload, PPTP control sessions through NAT, creation of related GRE conntrack entries, absence of helper log drops, and correct behavior for outbound call requests, inbound call replies, disconnect notifications, and unchanged session/echo messages.
