# Research: sources/linux/include/net/netfilter/nf_conntrack_tuple.h

## Purpose
This header defines the canonical conntrack tuple representation and tuple comparison helpers.

## Important APIs and Data Structures
`struct nf_conntrack_man` stores manipulable source address, source protocol union, and L3 protocol. `struct nf_conntrack_tuple` adds destination address, destination protocol union, direction, and protocol number. `struct nf_conntrack_tuple_mask` stores masks, and `struct nf_conntrack_tuple_hash` embeds a tuple in a hash node. Helpers dump tuples, compute direction from tuplehash pointer, compare source/destination/full tuples, compare masked tuples, and test all-zero masks.

## Control Flow
Protocol parsers fill original tuples from packets, conntrack core derives reply/inverse tuples, hash tables store tuplehashes, and NAT/manipulation code compares masked tuple fields when matching expectations or rules.

## Dependencies
It depends on netfilter address/protocol union types, hlist nulls, debug printing, and conntrack direction constants.

## Integration Points
It is the shared data contract between conntrack core, protocol trackers, NAT, expectations, ctnetlink, and helpers.

## Risks
Tuple layout is foundational; changes affect hashing, NAT, expectations, and userspace dumps. Direction calculation relies on tuplehash array layout in `struct nf_conn`.

## Test and Build Signals
Build signals are all conntrack users compiling. Runtime signals include stable tuple hashing, correct original/reply direction, masked expectation matches, and useful tuple debug output.
