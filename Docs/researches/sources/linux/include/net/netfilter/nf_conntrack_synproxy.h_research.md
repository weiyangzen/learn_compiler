# Research: sources/linux/include/net/netfilter/nf_conntrack_synproxy.h

## Purpose
This header defines the conntrack extension used by SYN proxy support.

## Important APIs and Data Structures
`struct nf_conn_synproxy` stores initial sequence and timestamp offset state. Helpers find/add the synproxy extension, and `nf_ct_add_synproxy()` adds it while handling allocation failure.

## Control Flow
SYN proxy code attaches extension state to a conntrack to remember sequence/timestamp translation needed after proxying the handshake.

## Dependencies
It depends on conntrack extensions and GFP allocation.

## Integration Points
It integrates nftables/iptables SYNPROXY handling with conntrack state.

## Risks
Missing extension state prevents later sequence/timestamp translation. Callers must handle allocation failures and avoid adding duplicate inconsistent state.

## Test and Build Signals
Build signals are synproxy and conntrack extension builds. Runtime signals include proxied TCP handshakes carrying expected sequence/timestamp adjustments.
