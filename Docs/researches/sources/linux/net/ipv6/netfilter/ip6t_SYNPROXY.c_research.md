# Research: sources/linux/net/ipv6/netfilter/ip6t_SYNPROXY.c

## Purpose
`ip6t_SYNPROXY.c` implements the IPv6 legacy xtables `SYNPROXY` target. It intercepts TCP handshakes, uses syncookies/options to validate clients, and only allows established flows to continue.

## Important APIs/Data Structures
The target uses `struct xt_synproxy_info` for configured TCP options, `struct synproxy_options` for parsed/encoded handshake state, and per-net `struct synproxy_net` stats/state. It calls `nf_ip6_checksum`, `synproxy_parse_options`, `synproxy_send_client_synack_ipv6`, `synproxy_recv_client_ack_ipv6`, `nf_synproxy_ipv6_init`, and conntrack namespace reference helpers.

## Control Flow
Packet handling first validates the IPv6 TCP checksum and reads the TCP header. Initial SYN packets increment stats, mask negotiated options against rule configuration, prepare timestamp cookies when enabled, send a SYN-ACK to the client, consume the skb, and return `NF_STOLEN`. Pure ACK packets are checked as client cookie ACKs; accepted ACKs are consumed/stolen, failed ACKs are dropped. Other packets continue through the table. Checkentry requires a non-inverted TCP protocol rule, takes a conntrack namespace reference, and initializes IPv6 synproxy state; destroy releases both.

## Dependencies
Dependencies include xtables, IPv6 checksum helpers, conntrack, the shared netfilter synproxy core, syncookies, TCP header parsing, and Kconfig selections `NETFILTER_SYNPROXY` and `SYN_COOKIES`.

## Integration Points
The target is valid on `LOCAL_IN` and `FORWARD`, typically in rules that also use conntrack state to intercept untracked or invalid SYN traffic. It updates per-net synproxy stats and uses IPv6-specific synproxy send/receive helpers.

## Risks
The target consumes skbs on handled handshakes, so caller paths must honor `NF_STOLEN`. Incorrect rule placement or missing TCP protocol constraints would break non-TCP traffic, which checkentry prevents. Conntrack/synproxy per-net references must remain balanced across rule insertion and removal.

## Test/Build Signals
Build signals include successful compilation with conntrack and synproxy enabled. Runtime signals include `syn_received` stat increments on SYNs, generated IPv6 SYN-ACK cookies, accepted valid ACKs returning `NF_STOLEN`, invalid ACKs returning `NF_DROP`, and rule insertion failing without a TCP protocol match.
