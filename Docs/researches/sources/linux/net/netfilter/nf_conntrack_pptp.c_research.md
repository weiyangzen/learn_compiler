# Research: sources/linux/net/netfilter/nf_conntrack_pptp.c

## Purpose
This module implements the PPTP control-channel conntrack helper. It tracks PPTP TCP control messages, records session and call state, creates GRE expectations for the data channel, and cooperates with the PPTP NAT helper when NAT is active.

## Important APIs/Data Structures
- `conntrack_pptp_help()` is the registered helper callback for TCP port `PPTP_CONTROL_PORT`.
- `struct nf_ct_pptp_master` stores session state, call state, PNS/PAC call IDs, and GRE keymaps.
- `pptp_inbound_pkt()` and `pptp_outbound_pkt()` implement PAC-to-PNS and PNS-to-PAC state transitions.
- `exp_gre()` allocates two GRE expectations, one for each direction, and registers GRE keymaps.
- `pptp_destroy_siblings()` removes GRE keymaps and kills or unexpects related GRE flows.
- `nf_nat_pptp_hook` lets the NAT module rewrite control messages and expectations.

## Control Flow
The helper ignores traffic until the TCP control connection is established. It parses TCP, PPTP packet, control header, and message payload using `skb_header_pointer()`, validates the PPTP control magic, checks per-message minimum size, then serializes state updates with `nf_pptp_lock`.

Original-direction messages drive outbound transitions such as start-session request, outgoing-call request, incoming-call reply, and call-clear request. Reply-direction messages validate server replies, establish PAC/PNS call IDs, and call `exp_gre()` when a call becomes connected. Disconnect notifications destroy sibling GRE state. Invalid control-state combinations are debug-logged but accepted.

## Dependencies
The module depends on conntrack helper/expectation APIs, conntrack core lookup, zones, TCP parsing, GRE conntrack keymap APIs, PPTP protocol structures, and optional NAT hooks.

## Integration Points
It registers one IPv4 TCP helper named `pptp`, exports `nf_nat_pptp_hook`, and calls exported GRE functions in `nf_conntrack_proto_gre.c`. The helper `destroy` callback cleans up GRE expectations when the master control conntrack is destroyed.

## Risks
The file documents important protocol limitations: it assumes control connections are PNS-to-PAC and supports only one call per session. Invalid PPTP state transitions are accepted rather than dropped, so correctness relies on expectation setup and teardown rather than strict enforcement. GRE expectation failures can leave control traffic accepted without data-channel tracking.

## Test/Build Signals
Build requires PPTP/GRE helper headers and optional NAT configuration. Useful runtime checks include PPTP session setup/teardown, outgoing and incoming call flows, GRE expectation creation in both directions, NATed PPTP calls, retransmitted control messages, and cleanup on disconnect or master destruction.
