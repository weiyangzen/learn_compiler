# Research: sources/linux/include/linux/netfilter/nf_conntrack_irc.h

## Purpose
`nf_conntrack_irc.h` declares the optional NAT hook used by the IRC conntrack helper when DCC or similar IRC payloads describe related connections.

## Important APIs/Data Structures
- `IRC_PORT` defines the default IRC port, 6667.
- `nf_nat_irc_hook_fn` is the NAT callback signature. It receives the skb, conntrack info, protocol offset, payload match offset and length, and an expectation object.
- `nf_nat_irc_hook` is the RCU-protected global NAT hook pointer.

## Control Flow
The IRC conntrack helper parses IRC control text and creates expectations for related connections such as DCC transfers. When NAT is available, the helper dereferences `nf_nat_irc_hook` under RCU and calls it to rewrite the matched payload and align the expectation with translated addresses or ports.

## Dependencies
The header depends on netfilter core declarations, skbuff, and conntrack expectation definitions. It uses conntrack direction/info types from the surrounding netfilter include chain.

## Integration Points
It bridges the IRC conntrack helper and optional IRC NAT helper without forcing a hard dependency. The callback participates in expectation setup for related flows discovered inside IRC messages.

## Risks
IRC payload parsing is text based and offset-sensitive, so NAT rewrites must validate match offsets and lengths against the current skb. RCU hook lifetime must be respected during module unload. Expectations must be consistent with the translated payload or related connections will fail to match.

## Test/Build Signals
Build IRC conntrack with and without NAT. Runtime tests should cover ordinary IRC control traffic, DCC expectation creation, NAT payload rewrite, malformed DCC strings, and module load/unload while tracked IRC sessions exist.
