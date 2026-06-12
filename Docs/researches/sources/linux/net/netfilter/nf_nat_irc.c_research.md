# Research: sources/linux/net/netfilter/nf_nat_irc.c

## Purpose
`nf_nat_irc.c` rewrites IRC DCC payloads so advertised IPv4 address and port values match the NAT mapping, and creates related expectations for DCC connections.

## Important APIs/data structures
- `nat_helper_irc` registers the IRC NAT helper.
- `help()` is published through `nf_nat_irc_hook`.
- The helper uses `nf_nat_exp_find_port()`, `nf_nat_follow_master`, and `nf_nat_mangle_tcp_packet()`.

## Control flow
The helper uses the reply tuple destination address as the advertised address, saves the expected TCP port, marks the expectation as reply direction, and sets the expectation function to follow the master NAT. It reserves a usable port, formats the DCC replacement as decimal IPv4 address plus port, and rewrites the matched TCP payload. On reservation or rewrite failure it logs, unexpects the related connection, and drops.

## Dependencies
The file depends on IRC conntrack hook declarations, conntrack expectations, NAT helper registration, and generic TCP NAT payload mangling.

## Integration points
The IRC conntrack helper calls `nf_nat_irc_hook` when it finds a DCC address/port payload. Module init registers the helper and publishes the RCU hook; exit unregisters and synchronizes. A legacy `ports` parameter only logs guidance.

## Risks
The helper is IPv4-format specific because DCC payloads use a decimal IPv4 address. TCP payload length changes require sequence adjustment. Expectation cleanup on rewrite failure is required to avoid opening stale ports.

## Test/build signals
Runtime tests should cover IRC DCC CHAT/SEND-style payloads through NAT, port collision fallback, sequence adjustment, failure cleanup, and module unload. Build coverage requires IRC conntrack helper and NAT helper support.
