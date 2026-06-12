# Research: sources/linux/drivers/s390/net/qeth_ethtool.c

## Purpose
This file implements the shared ethtool operations for qeth netdevices. It reports card and TX queue statistics, ring sizes, driver information, channel counts, timestamp support, RX copybreak tunable state, per-queue and global TX completion coalescing, and link settings.

## Important APIs/Data Structures
- `struct qeth_stats` maps ethtool stat names to offsets in qeth statistic structures.
- `txq_stats[]` describes per-output-queue counters from `struct qeth_out_q_stats`.
- `card_stats[]` describes card-wide receive counters from `struct qeth_card_stats`.
- `qeth_ethtool_ops` is the exported ethtool operation table installed by qeth netdevice setup.
- Coalescing helpers read and write `queue->coalesce_usecs` and `queue->max_coalesced_frames`.

## Control Flow
Statistics are exposed by computing a count from the number of output queues, emitting matching strings, then copying `u64` values from card and queue stats by offset. Coalescing is supported only for IQD devices, and a request with both coalescing fields zero is rejected. Channel changes validate nonzero counts, stay within available QDIO output queues, reject priority-queueing conflicts, and apply IQD-specific minimum and downgrade restrictions before updating real TX queues. Link settings are derived from cached `card->info.link_info` and translated into ethtool advertised/supported modes.

## Dependencies
This file depends on Linux ethtool APIs, qeth core card/queue structures, qeth device predicates such as `IS_IQD()` and `IS_LAYER2()`, queue iteration helpers, TX timer arming, queue-count reconfiguration, feature checks, and cached link information from the qeth core.

## Integration Points
The exported `qeth_ethtool_ops` binds this file to the Linux netdevice ethtool interface. It integrates with QDIO queues for statistics and coalescing, qeth private netdevice state for desired queue count and RX copybreak, and the link-info update path that maintains speed, duplex, port, and link mode. Channel updates interact with the same TX queue counts used by qeth transmit selection.

## Risks
The statistics table uses raw offsets and assumes fields are `u64`, so structure changes must keep table definitions synchronized. Channel changes can disrupt IQD queue semantics, especially because TX queue 0 is reserved for multicast in some paths. Coalescing is IQD-only and must avoid silently accepting unsupported OSA settings. Link-mode reporting is based on cached hardware information, so stale link data can produce misleading ethtool output.

## Test/Build Signals
Build signals include successful compilation against the ethtool operation signatures and qeth stat structures. Runtime checks include `ethtool -S` string/count/value alignment, `ethtool -l/-L` queue count validation, IQD-only acceptance of coalescing and timestamp info, `ethtool --show-tunable/--set-tunable rx-copybreak`, and link mode reporting through `ethtool` link settings.
