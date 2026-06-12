# Research: sources/linux/include/net/ipv6_frag.h

## Purpose
This header defines IPv6 fragment reassembly queue metadata, defrag user identifiers, hash/compare helpers, expiration handling, and first-fragment upper-layer truncation detection.

## Important APIs and Data Structures
- `enum ip6_defrag_users` identifies local delivery and conntrack/bridge defragmentation users with separated ranges.
- `struct frag_queue` embeds `struct inet_frag_queue` and adds ingress ifindex, next-header offset, and accumulated ECN state.
- Inline helpers initialize queues, hash keys and objects, compare rhashtable keys, expire fragment queues, and detect truncated upper-layer headers in the first fragment.

## Control Flow
Fragment queues are initialized from `frag_v6_compare_key`, stored in inet-frag infrastructure, and hashed with `jhash2`. On timeout, `ip6frag_expire_frag_queue` marks the queue for drop, kills it, optionally flushes if the directory is dead, updates IPv6 reassembly stats, and sends ICMPv6 time exceeded only when the first fragment exists.

## Dependencies
The header depends on ICMPv6, kernel helpers, address configuration, IPv6 core helpers, and inet fragment infrastructure. Operational code is gated by `CONFIG_IPV6`.

## Integration Points
It integrates IPv6 reassembly with conntrack defrag users, inet fragment queues, device lookup for stats, ICMPv6 error generation, and extension header parsing through `ipv6_skip_exthdr`.

## Risks
Expiration manipulates queue flags and skb tree state under both RCU and queue spinlock. `sk_buff::dev` overlaps with rbnode, so the head skb must be pulled before assigning `dev`. Truncation detection returns false for non-first fragments or parse failures, so callers must understand the conservative behavior.

## Test and Build Signals
Runtime signals include IPv6 fragment reassembly, timeout ICMP generation, stats increments for `REASMFAILS` and `REASMTIMEOUT`, conntrack defrag paths, directory teardown, and malformed first fragments with truncated TCP/UDP/ICMPv6 headers.
