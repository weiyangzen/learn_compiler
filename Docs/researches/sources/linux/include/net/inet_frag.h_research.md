# Research: sources/linux/include/net/inet_frag.h

## Purpose
Defines generic IPv4/IPv6 fragment queue infrastructure, memory accounting, ECN aggregation, queue lookup, insertion, reassembly, and teardown APIs.

## Important APIs/Data Structures
`struct fqdir` holds per-netns fragment queue sysctls, rhashtable, memory counter, and destruction work. `struct inet_frag_queue` stores v4/v6 keys, timer, lock, refcount, rb-tree of fragments, tail/run pointers, timestamp, total/meat lengths, flags, max size, and directory. `struct inet_frags` describes cache, constructor/destructor, expiry, rhashtable params, and lifecycle refs. ECN constants and `ip_frag_ecn_table` support RFC 3168 reassembly.

## Control Flow
Fragment subsystems initialize `inet_frags` and per-net `fqdir`, find or create queues by key, insert fragments into the rb-tree, update memory and queue flags, prepare and finish reassembly, flush or kill queues on completion/timeout, and release references through `inet_frag_putn()`.

## Dependencies
Depends on rhashtable types, completions, IPv6 addresses, rbtrees, refcounts, drop reasons, timers, skbs, workqueues, and RCU.

## Integration Points
Used by IPv4 and IPv6 defragmentation, netfilter conntrack defrag users, virtual server, AF_PACKET/macvlan defrag paths, and per-netns fragment sysctls.

## Risks
Fragment overlap and duplicate insertion return distinct codes and must be handled carefully. Memory accounting uses atomics and thresholds; failure to subtract truesize leaks quota. Queue flags distinguish complete, dead hash, and drop behavior. Reassembly has concurrency through timers, locks, refs, and RCU.

## Test/Build Signals
Signals include IPv4/IPv6 reassembly, duplicate and overlap rejection, ECN combination validation, timeout expiry, memory high/low threshold behavior, namespace teardown, and drop reason propagation.
