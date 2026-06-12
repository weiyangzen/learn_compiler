# Research: sources/linux/net/netfilter/xt_NFQUEUE.c

## Purpose
`xt_NFQUEUE.c` implements the `NFQUEUE` target, sending packets to userspace netfilter queues with optional fanout and bypass behavior.

## Important APIs/Data Structures
It supports revisions 0 through 3 using `xt_NFQ_info`, `_v1`, `_v2`, and `_v3`. Queue verdicts are built with `NF_QUEUE_NR()`. Multi-queue distribution uses `nfqueue_hash()` or CPU fanout and a randomized jhash seed.

## Control Flow
Revision 0 sends to a single queue. Revision 1 can hash across a queue range. Revision 2 adds a bypass flag. Revision 3 supports flag masks including CPU fanout and bypass. Checkentry initializes the hash seed, rejects zero queues, queue ranges above 65535, and invalid revision-specific flags.

## Dependencies
The file depends on x_tables, netfilter queue verdict encoding, queue hash helpers, SMP CPU id access, and random seed initialization.

## Integration Points
It registers `NFQUEUE` for `NFPROTO_UNSPEC`, making it available across supported xtables families including ARP aliases.

## Risks
Queue range arithmetic must avoid overflow beyond 16-bit queue ids. CPU fanout can reorder flow affinity compared with hash fanout. Bypass changes failure behavior when no userspace queue is available.

## Test/Build Signals
Build queue support. Test all revisions, zero queue count, max queue id bounds, hash fanout consistency, CPU fanout, bypass verdict flags, and ARP/IPv4/IPv6 family use.
