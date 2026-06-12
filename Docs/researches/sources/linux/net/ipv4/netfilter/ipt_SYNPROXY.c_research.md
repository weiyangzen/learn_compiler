# Research: sources/linux/net/ipv4/netfilter/ipt_SYNPROXY.c

## Purpose
Implements the IPv4 `SYNPROXY` xtables target, intercepting TCP handshakes and using syncookies to protect backends from SYN flood resource usage.

## Important APIs/Data Structures
Registers `synproxy_tg4_reg`, an `xt_target` named `"SYNPROXY"` for IPv4 local-in and forward hooks. Payload is `struct xt_synproxy_info`; runtime uses `struct synproxy_net`, `struct synproxy_options`, and TCP headers.

## Control Flow
The target verifies TCP checksum, parses TCP options, handles initial SYN packets by recording stats, negotiating configured options, initializing timestamp cookies when needed, sending a SYN-ACK to the client, consuming the skb, and returning `NF_STOLEN`. Pure ACKs are validated through `synproxy_recv_client_ack`; accepted ACKs are consumed, failed ones drop. Other packets continue. Checkentry requires a positive TCP rule, obtains conntrack namespace resources, and initializes IPv4 synproxy state; destroy releases both.

## Dependencies
Depends on x_tables, iptables IPv4 entry metadata, generic `NETFILTER_SYNPROXY`, conntrack namespace references, syncookies, and `nf_synproxy` IPv4 helpers.

## Integration Points
Used as an xtables target resolved by `ip_tables.c`, normally in firewall rules that also use conntrack state. Per-net synproxy state is shared with generic synproxy infrastructure.

## Risks
Checksum and option parsing failures drop packets. Resource reference symmetry between checkentry and destroy is important for module/table lifecycle. Misconfigured rules that are not TCP-specific are rejected, but rule ordering with conntrack still determines whether SYNPROXY is effective.

## Test/Build Signals
Builds under `CONFIG_IP_NF_TARGET_SYNPROXY`. Runtime signals include successful rule insertion, SYN interception producing SYN-ACK, valid ACK completion, stats increments, conntrack namespace ref cleanup on rule removal, and rejection of non-TCP rules.
