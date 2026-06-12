# Research: sources/linux/net/psample/psample.c

## Purpose

`psample.c` implements a generic netlink channel for sampled packets and metadata. Kernel producers obtain a sample group, publish packet samples to listeners, and release groups when unused.

## Important APIs and Data Structures

Global state is `psample_groups_list` protected by `psample_groups_lock`. `struct psample_group` instances track net namespace, group number, refcount, sequence, list node, and RCU freeing. Exported APIs are `psample_group_get()`, `psample_group_take()`, `psample_group_put()`, and `psample_sample_packet()`. The generic netlink family is `psample_nl_family` with config and sample multicast groups.

## Control Flow

Module init registers the generic netlink family. Producers call `psample_group_get()` to find or create a per-net group, causing a config multicast notification. `psample_sample_packet()` first checks for sample listeners, computes metadata and truncated data length within `PSAMPLE_MAX_PACKET_SIZE`, allocates a genl skb, appends ingress/egress ifindexes, sample rate, original size, group number/sequence, queue/latency metadata, timestamp, protocol, packet bytes, optional tunnel metadata, user cookie, and probability flag, then multicasts to the sample group. Releasing the final group ref sends a delete notification and frees the group by RCU.

## Dependencies

The file depends on generic netlink, net namespaces, skbuff copying, timekeeping, spinlocks, RCU freeing, exported psample UAPI definitions, and optional IP tunnel metadata helpers under `CONFIG_INET`.

## Integration Points

Networking subsystems that sample packets use the exported group and sample APIs. Userspace subscribes to psample generic netlink multicast groups to discover groups and receive samples. Tunnel metadata serialization integrates with `dst_metadata`/IP tunnel state when present.

## Risks

Message sizing is the main correctness risk: metadata length and data truncation must match every attribute emitted, especially optional tunnel/user-cookie fields. Group refcounting is manual and protected by a spinlock; missing puts leak groups, while extra puts can destroy active groups. `group->seq++` is not separately locked in `psample_sample_packet()`, so concurrent producers can race sequence updates unless callers serialize or accept relaxed sequencing.

## Test and Build Signals

Tests should create multiple groups per net namespace, dump groups, subscribe to config/sample multicast groups, emit samples with truncation, cookies, probability mode, queue/latency metadata, and tunnel metadata. Build should cover `CONFIG_INET` enabled and disabled, plus module load/unload with no remaining groups.
