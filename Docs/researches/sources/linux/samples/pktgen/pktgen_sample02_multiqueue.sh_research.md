# Research: sources/linux/samples/pktgen/pktgen_sample02_multiqueue.sh

## Purpose
Demonstrate multi-CPU pktgen transmission by assigning one logical pktgen device name, `DEV@thread`, to each selected kernel pktgen thread.

## Important APIs/Data Structures
Uses `pg_thread` to clear/add devices and `pg_set` to configure per-device attributes. Key pktgen settings are `QUEUE_MAP_CPU`, `count`, `clone_skb`, `pkt_size`, `delay`, `NO_TIMESTAMP`, destination ranges, optional UDP checksum, and random UDP source-port range `9..109`.

## Control Flow
The script parses shared parameters, fills defaults, validates address/port settings, optionally resets pktgen, loops from `F_THREAD` to `L_THREAD`, configures each `DEV@thread`, then starts pktgen and prints compact result summaries unless in append mode.

## Dependencies
Requires root, pktgen support, multi-queue-capable device behavior for meaningful queue mapping, and adjacent helper scripts.

## Integration Points
Integrates with pktgen per-thread proc files and device TX queue selection.

## Risks
Incorrect IRQ affinity outside this script can mask intended queue/CPU locality. `APPEND` preserves old thread state.

## Test/Build Signals
No compilation. Results are the `Result:` sections from `/proc/net/pktgen/DEV@thread`.
