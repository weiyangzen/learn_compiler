# Research: sources/linux/include/net/netfilter/nf_synproxy.h

## Purpose
Defines shared SYN proxy state, statistics, TCP option parsing, cookie initialization, SYN-ACK emission, ACK validation, and family hook entry points for SYNPROXY support.

## Important APIs/Data Structures
`struct synproxy_stats` tracks entries, SYNs received, cookie-invalid, cookie-valid, cookie-retrans, connection-reopened, and cookie-rejected counters. `struct synproxy_net` stores per-net stats and hook ops for IPv4/IPv6. `struct synproxy_options` stores parsed timestamp, MSS, window scale, SACK, ECN, and option flags. APIs parse options, initialize timestamp cookies, send client SYN-ACKs, validate client ACKs, run IPv4/IPv6 hooks, and initialize/finalize per-family state. `synproxy_pernet()` fetches namespace state through `net_generic()`.

## Control Flow
On SYN, options are parsed and encoded into a cookie-backed SYN-ACK without opening a backend connection. On ACK, the cookie is validated and connection setup can continue. IPv4/IPv6 hook functions attach this flow to netfilter processing, with per-net initialization wiring hook ops and stats.

## Dependencies
Depends on TCP headers/options, sk_buffs, conntrack SYNPROXY info, pernet generic IDs, netfilter hook state, optional IPv6 support, and per-CPU stats.

## Integration Points
Used by SYNPROXY targets/expressions in netfilter and per-network namespace infrastructure. The pernet object is looked up by `synproxy_net_id`.

## Risks
Cookie option encoding must preserve negotiated TCP options and reject forged ACKs. IPv6 support is conditional; callers need stubs when `CONFIG_IPV6` is off. Hook registration and stats lifetime must follow namespace creation/destruction.

## Test/Build Signals
Build signals include IPv4 and optional IPv6 SYNPROXY configurations. Runtime signals include SYN-ACK generation, valid ACK acceptance, invalid cookie rejection, retransmit statistics, and clean per-net init/fini.
