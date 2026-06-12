# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.h

## Purpose
`fbnic_hw_stats.h` defines the software representation of fbnic hardware counters and declares the public stats collection APIs. It groups counters by hardware block so ethtool, debugfs, reset, and queue code can share a single accumulated stats model.

## Important APIs/Data Structures
- `struct fbnic_stat_counter` stores accumulated `value`, old raw 32/64-bit hardware snapshot, and a `reported` flag for MAC-style stats.
- `struct fbnic_hw_stat` groups frame and byte counters.
- PHY/MAC structures include FEC, PCS lane symbol errors, Ethernet MAC, pause, control, and RMON stats.
- Datapath structures include TMI, TTI, RPC parser counters, RXB enqueue/fifo/dequeue counters, per-queue hardware stats, and PCIe outbound counters.
- `struct fbnic_hw_stats` aggregates all groups and includes a spinlock protecting most hardware stats access.
- Public APIs read raw 64-bit split counters, reset/init stats, and refresh queue, 32-bit, or full hardware stats.

## Control Flow
The header defines storage and call contracts. The implementation initializes the lock, snapshots raw counters, then periodically refreshes deltas into the nested counter structures. Consumers read the accumulated `value` fields, usually after calling a refresh helper.

## Dependencies
- Linux ethtool definitions for RMON histogram sizing.
- Linux spinlock definitions.
- `fbnic_csr.h` for array sizes such as PCS lanes, RXB indices, and queue counts.

## Integration Points
- `fbnic_hw_stats.c` implements the declared APIs and populates all structures.
- `fbnic_ethtool.c` maps many nested fields to named ethtool statistics and extended stats.
- `fbnic_debugfs.c` reads PCIe counters from this aggregate.
- MAC-specific callbacks populate the MAC/PHY-related substructures.

## Risks
- Nested field layout is part of the ethtool stats offset contract in `fbnic_ethtool.c`; reordering or type changes can break reported stats.
- `reported` controls whether some MAC counters are copied to standard ethtool structures, so producers must set it consistently.
- Fixed array sizes are tied to hardware register counts; mismatches can lead to underreporting or out-of-bounds access in implementation loops.

## Test/Build Signals
- Build catches missing register-count constants and offset/type mismatches.
- Runtime signals include correct ethtool stat count/string alignment, stable per-queue counts, and valid FEC/PHY/MAC/RMON data.
- Tests should include counter wraparound and reset/rebaseline behavior.
