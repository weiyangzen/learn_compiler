# Research: sources/linux/include/net/netfilter/nf_conntrack_seqadj.h

## Purpose
This header defines TCP sequence adjustment state for conntrack/NAT helpers that change payload length.

## Important APIs and Data Structures
`struct nf_ct_seqadj` stores correction position and before/after offsets. `struct nf_conn_seqadj` carries adjustment state for both directions. Helpers find/add the extension and APIs initialize, set, mark skb TCP seq adjustment, and adjust packet sequence/acknowledgement values.

## Control Flow
A helper/NAT path initializes seqadj when payload mangling occurs, records offset changes for a direction, marks skbs needing adjustment, and later `nf_ct_seq_adjust()` rewrites TCP sequence fields and checksums consistently.

## Dependencies
It depends on conntrack extensions, TCP/sk_buffs, IP conntrack direction info, and NAT/helper payload modification paths.

## Integration Points
It integrates NAT helpers and application helpers with TCP stream correctness after payload length changes.

## Risks
Incorrect offset accounting breaks TCP streams. Adjustments must be direction-specific, ordered by sequence position, and checksum-safe.

## Test and Build Signals
Build signals are NAT/helper seqadj users compiling. Runtime signals include payload-mangled TCP connections continuing with valid sequence/ack numbers.
