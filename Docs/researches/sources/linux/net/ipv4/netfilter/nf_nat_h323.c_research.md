# Research: sources/linux/net/ipv4/netfilter/nf_nat_h323.c

## Purpose
Provides NAT support hooks for the H.323 conntrack helper. It rewrites H.225/H.245 embedded IPv4 address/port fields and installs NAT expectations for related RTP/RTCP, T.120, H.245, Q.931, RAS, and call-forwarding connections.

## Important APIs/Data Structures
Defines `nathooks`, a `struct nfct_h323_nat_hooks` published through `nfct_h323_nat_hook`. Key helpers include `set_addr`, `set_h225_addr`, `set_h245_addr`, `set_sig_addr`, `set_ras_addr`, `nat_rtp_rtcp`, `nat_t120`, `nat_h245`, `nat_q931`, and `nat_callforwarding`. Expectation callbacks are `ip_nat_q931_expect` and `ip_nat_callforwarding_expect`, registered as `nf_ct_helper_expectfn`.

## Control Flow
Payload rewrite helpers call TCP or UDP NAT mangle functions, then refresh the packet data pointer because mangling can relocate skb data. NAT setup functions assign expectation directions, saved protocols/addresses, expectation callbacks, and mapped ports. They search or allocate related ports, install expectations, rewrite embedded signaling addresses to the NATed tuple, and unwind expectations if rewriting fails. Module init publishes hooks and registers named expectation functions; exit clears the RCU hook, unregisters functions, and waits for RCU readers.

## Dependencies
Depends on `nf_nat`, NAT helper mangle APIs, conntrack helper/expectation infrastructure, H.323 conntrack parser types and callbacks, TCP/UDP header layout, and RCU hook publication.

## Integration Points
The H.323 conntrack helper calls these NAT hooks when NAT is active. Related connection expectations use NAT callbacks to follow the master connection or apply H.323-specific source/destination manipulations.

## Risks
H.323 embeds multiple address formats and related-channel expectations; incorrect rewriting can break calls or open wrong pinholes. TCP mangling may change skb layout, making data pointer refresh mandatory. Expectation installation needs careful rollback on port conflicts or payload rewrite failure. RCU publication must prevent callbacks after module unload.

## Test/Build Signals
Tests should exercise H.225/H.245 address rewriting over TCP and UDP, RTP/RTCP paired port allocation, T.120 and H.245 expectations, Q.931 and call-forwarding NAT callbacks, expectation conflict rollback, and module unload after clearing `nfct_h323_nat_hook`.
