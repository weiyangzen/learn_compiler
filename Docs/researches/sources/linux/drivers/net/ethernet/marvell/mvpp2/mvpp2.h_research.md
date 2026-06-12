# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2.h

## Purpose
`mvpp2.h` is the central shared header for the Marvell PPv2 Ethernet driver. It defines hardware register offsets and bit fields, sizing constants, descriptor layouts, global and per-port state structures, queue/BM/RSS/RFS data models, and cross-file function prototypes.

## Important APIs and Data Structures
- Register macros cover RX/TX DMA, parser, classifier, RSS, BM, interrupts, counters, scheduler, GMAC/XGMAC, flow control, TAI/PTP, and descriptor fields.
- `struct mvpp2` is the shared device state: mapped register regions, clocks, port list/map, TAI pointer, thread/lock state, aggregate TX queues, BM pools, parser shadow state, debugfs data, RSS tables, page pools, and shared locks.
- `struct mvpp2_port` is the per-network-port state: port identity, MMIO bases, RX/TX queue arrays, netdev, XDP program, BM pools, qvectors, statistics, phylink/PCS/PHY state, RFS rules, RSS context mapping, hardware timestamping state, and flow-control flags.
- Queue structures include `struct mvpp2_queue_vector`, `struct mvpp2_tx_queue`, `struct mvpp2_rx_queue`, and per-CPU TX/stat/control structures.
- Descriptor structures model PPv2.1 and PPv2.2/2.3 TX/RX hardware layouts, wrapped by opaque `struct mvpp2_tx_desc` and `struct mvpp2_rx_desc` unions.
- `struct mvpp2_rfs_rule`, `struct mvpp2_ethtool_fs`, and `struct mvpp2_rss_table` support classifier/RSS features implemented in `mvpp2_cls.c`.
- Prototypes expose MMIO accessors, debugfs lifecycle, flow-control, and optional PTP/TAI helpers.

## Control Flow
The header does not execute logic beyond small inline helpers, but it defines the state transitions that implementation files share. Driver setup fills `struct mvpp2`, creates ports, allocates queues and BM pools, initializes parser/classifier/RSS/debugfs state, and then runtime RX/TX paths operate through descriptor rings, qvectors, page pools, and per-CPU queues. The conditional PTP block either declares real TAI functions or provides no-op/error stubs.

## Dependencies
The header depends on Linux networking and kernel infrastructure: `net_device`, phylink/PHY, interrupts, timestamping, flow offload, page pool, BPF/XDP, DMA types, clocks, regmap, debugfs dentries, workqueues, spinlocks, mutexes, NAPI, and ethtool structures. Within the listed subset, `mvpp2_cls.h`, `mvpp2_cls.c`, and `mvpp2_debugfs.c` consume many classifier, RSS, RFS, port, and debugfs declarations from this file.

## Integration Points
- `mvpp2_cls.c` uses classifier/RSS register macros, `struct mvpp2`, `struct mvpp2_port`, RFS/RSS structures, and MMIO prototypes.
- `mvpp2_debugfs.c` uses device/port state, debugfs fields, parser/classifier constants, and helper prototypes to expose live hardware state.
- The Makefile makes this header part of the mandatory build surface for `mvpp2_main.o`, `mvpp2_prs.o`, `mvpp2_cls.o`, and `mvpp2_debugfs.o`.
- Optional `CONFIG_MVPP2_PTP` integration is represented by TAI prototypes or inline stubs.

## Risks
- This file is a broad coupling point: register definitions, state layout, and prototypes must remain synchronized with all implementation files.
- Hardware descriptor structures are ABI-like definitions; field order, width, and endianness must not drift from hardware expectations.
- Many constants encode hardware table sizes and queue limits, so off-by-one or mismatch errors can corrupt classifier, RSS, BM, or descriptor programming.
- Conditional stubs can make PTP-disabled builds compile while silently disabling timestamp behavior.
- The global `struct mvpp2` contains shared mutable parser/classifier/RSS/debugfs state, requiring implementation files to honor locking and lifetime rules.

## Test and Build Signals
- Successful `CONFIG_MVPP2` builds validate that the shared declarations match all mandatory objects.
- Builds with `CONFIG_MVPP2_PTP` on and off validate the conditional TAI interface.
- Runtime signals include correct port bring-up, RX/TX descriptor operation, RSS/RFS ethtool behavior, debugfs creation, XDP behavior, BM pool operation, and hardware timestamping when enabled.
- Static analysis should focus on structure-size assumptions, endian annotations, register bit masks, and array bounds derived from constants in this header.
