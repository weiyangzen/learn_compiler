# Research: sources/linux/include/linux/netfilter/nf_conntrack_pptp.h

## Purpose
Defines the in-kernel PPTP conntrack helper interface, including PPTP control message wire structures, control-session/call state tracking, and optional NAT hooks for rewriting PPTP control payloads and installing GRE expectations.

## Important APIs/Data Structures
`pptp_msg_name()` maps PPTP message IDs to names for diagnostics. `nf_ct_pptp_master` stores per-master control session state, call state, PAC/PNS call IDs, and GRE keymaps by conntrack direction. `nf_nat_pptp` stores NAT-translated call IDs. The `Pptp*` structures model the PPTP control protocol payloads, collected in `union pptp_ctrl_union`. `nf_nat_pptp_hook` exposes NAT callbacks for inbound/outbound control messages, GRE expectation setup, and expectation finalization.

## Control Flow
This header does not implement packet handling; it defines the state machine vocabulary that PPTP helper code uses while parsing TCP control traffic on port 1723. Parsed `PptpControlHeader` message types select a union member, update `nf_ct_pptp_master`, and optionally invoke RCU-protected NAT hook callbacks to rewrite control payloads or prepare related GRE flows.

## Dependencies
Depends on netfilter core types, `sk_buff`, fixed-width kernel types, conntrack common direction/state definitions, conntrack expectations, and UAPI conntrack tuple direction constants.

## Integration Points
Integrates PPTP control tracking with conntrack expectations for GRE data channels and with NAT through the global `nf_nat_pptp_hook` pointer. Consumers must coordinate the PPTP TCP control connection, GRE tuple/keymap management, and conntrack direction indexing.

## Risks
The wire structures mix host-endian reserved fields and big-endian protocol fields, so parsers must avoid accidental endian conversion mistakes. The per-conntrack keymap array is a fixed directional map, so multiple simultaneous call mappings require careful lifetime handling. NAT hook access must use RCU rules.

## Test/Build Signals
Build coverage comes from configurations enabling PPTP conntrack/NAT helpers. Useful tests include PPTP setup/teardown, inbound and outbound call flows, GRE expectation creation, NAT call-ID rewriting, and malformed/truncated control packets.
