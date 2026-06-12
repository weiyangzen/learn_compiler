# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.c

## Purpose
`fbnic_hw_stats.c` reads, resets, accumulates, and exposes fbnic hardware statistics. It converts raw 32-bit and split 64-bit hardware counters into monotonic software counters across resets and power state changes.

## Important APIs/Data Structures
- `fbnic_hw_stat_rst32()` and `fbnic_hw_stat_rd32()` snapshot and delta 32-bit counters.
- `fbnic_stat_rd64()` reads split 64-bit counters safely by checking upper-word stability.
- `fbnic_hw_stat_rst64()` and `fbnic_hw_stat_rd64()` snapshot and delta split 64-bit counters.
- Reset/read families cover TMI, TTI, RPC, RXB FIFO/enqueue/dequeue, per-queue RDE, PCIe PUL, PHY, and MAC stats.
- Public APIs include `fbnic_reset_hw_stats()`, `fbnic_init_hw_stats()`, `fbnic_get_hw_q_stats()`, `fbnic_get_hw_stats32()`, and `fbnic_get_hw_stats()`.

## Control Flow
Initialization creates the stats spinlock and resets all tracked counters by recording current hardware values. Later refreshes take the spinlock, read raw registers, add deltas to accumulated software values, and update old snapshots. `fbnic_get_hw_stats32()` updates only 32-bit and MAC/PHY-facing stat groups that do not require split 64-bit reads, while `fbnic_get_hw_stats()` also refreshes 64-bit byte and PCIe counters. MAC stats are reset outside the spinlocked block and require RTNL protection once the netdev is registered.

## Dependencies
- Linux RTNL assertions and spinlock usage through `fbnic_hw_stats.h`.
- `fbnic.h` for register accessors, device state, and MAC operation pointers.
- CSR counter register definitions from `fbnic_csr.h`.
- MAC operation callbacks for FEC, PCS, Ethernet MAC, pause, control, and RMON stats.

## Integration Points
- `fbnic_ethtool.c` calls hardware stat refresh and reports counters through ethtool stats, FEC, PHY, MAC, pause, control, and RMON callbacks.
- `fbnic_debugfs.c` refreshes stats before printing PCIe stats.
- Queue/Rx/Tx paths can request per-queue hardware stats through `fbnic_get_hw_q_stats()`.
- PCI reset and driver initialization paths use reset/init helpers to re-baseline counters.

## Risks
- Split 64-bit counter reads can be inconsistent if upper bits change too quickly; the code warns once and returns only upper bits in that case.
- Accumulation relies on unsigned wraparound semantics for 32-bit counters.
- Locking differs between general hardware stats and MAC stats; callers must respect RTNL expectations for MAC stat access.
- Register offsets with non-unit high-word offsets, such as RXB byte counters using offset `4`, must remain accurate.

## Test/Build Signals
- Build signals require all CSR register names and stat structures to match.
- Runtime signals include monotonic ethtool stats across refreshes, zero-based stats after init/reset, plausible PCIe and RXB counters in debugfs/ethtool, and no lockdep issues around RTNL/stat locks.
- Hardware traffic tests should exercise TMI/TTI drops, parser errors, RXB levels, per-queue drops, and MAC/RMON counters.
