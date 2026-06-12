# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_main.h

## Purpose

`sparx5_main.h` is the central internal contract for the Sparx5 switch driver. It defines chip IDs, global constants, shared state structures, operation tables, subsystem prototypes, and low-level register accessor helpers. The header lets the driver split implementation across many source files while sharing a common `struct sparx5` device object and `struct sparx5_port` netdev-private object.

## Important APIs and Data Structures

- Target and feature enums: `enum spx5_target_chiptype`, `enum sparx5_feature`, `enum sparx5_core_clockfreq`, and port VLAN/tagging enums encode hardware family, optional capabilities, clock configuration, and ingress/egress VLAN behavior.
- Global constants define hardware and driver limits such as `SPX5_PORTS`, `SPX5_PORTS_ALL`, PGID indexes, `PGID_TABLE_SIZE`, IFH length, `NULL_VID`, MACT/stats work delays, queue count, buffer size, FDMA channel/DCB sizes, PHC count, and IFH PTP rewrite/PDU values.
- `struct sparx5_port_config` captures a port's physical interface, speed, bandwidth, media, pause, SerDes, RGMII/SGPIO, and power/autoneg settings.
- `struct sparx5_port` is the per-port runtime object behind each netdev. It links to the parent `sparx5`, OF node, SerDes, phylink state, VLAN defaults, signal-detect settings, PTP TX state, multicast-router state, and TC template list.
- `struct sparx5` is the main device object. It stores platform/device pointers, chip identity, feature bits, register base pointers, port array, stats work state, switchdev notifiers, bridge/VLAN bitmaps, software MACT/MDB lists and locks, frame I/O state, PTP state, VCAP control, PGID allocation map, mirror entries, debugfs root, and match data.
- `struct sparx5_match_data`, `struct sparx5_consts`, `struct sparx5_regs`, and `struct sparx5_ops` abstract silicon-specific register tables, hardware limits, callbacks, and IO mapping.
- FDMA and PTP structures such as `struct sparx5_rx`, `struct sparx5_tx`, `struct sparx5_tx_buf`, `struct sparx5_phc`, and `struct sparx5_skb_cb` define packet I/O and timestamping state shared across the driver.
- Inline register helpers `spx5_offset()`, `spx5_addr()`, `spx5_inst_addr()`, `spx5_rd()`, `spx5_wr()`, `spx5_rmw()`, and instance variants are the common read/write interface over generated register macro arguments.

## Control Flow

This header does not implement a top-level algorithm, but it defines the call graph contracts that `sparx5_main.c` and subsystem files use. `mchp_sparx5_probe()` consumes `struct sparx5_match_data`, initializes `struct sparx5`, fills `sparx5->regs[]`, creates `struct sparx5_port` instances, then calls subsystem init functions declared here.

Register access flow is standardized around generated register macros. A macro such as `LRN_COMMON_ACCESS_CTRL` expands into the target ID, instance counts, group offsets, register offsets, and widths expected by `spx5_rd()` or `spx5_wr()`. The helper computes an address from `sparx5->regs[]`, performs bounds warnings with `WARN_ON()`, and issues `readl()` or `writel()`.

Subsystem integration uses prototypes grouped by source file. For example, packet/frame DMA functions handle extraction and injection, MACT functions manage FDB hardware/software state, VLAN and PGID functions maintain forwarding masks, PTP functions manage PHCs and timestamps, and VCAP/PSFP/policer/mirror functions provide traffic-control offload support.

## Dependencies

- Linux kernel headers for types, PHY/PHYLINK, netdevice, VLAN, bitmaps, timestamping, PTP clocks, high-resolution timers, debugfs, and flow offload.
- FDMA support through `<fdma_api.h>`.
- Generated Sparx5 register definitions from `sparx5_main_regs.h`.
- External operations and ops tables declared here but implemented in other driver files, such as phylink MAC/PCS ops, ethtool ops, and optional DCB ops.
- Kernel MMIO primitives `readl()` and `writel()` are used by the inline register helpers.

## Integration Points

- Every Sparx5 source file that needs shared device state, register access, or cross-subsystem calls includes this header.
- `sparx5_main.c` fills the `struct sparx5_match_data` and stores it in `sparx5->data`; other subsystems read constants and callbacks from that field.
- `sparx5_mactable.c` depends on `struct sparx5` fields `lock`, `mact_lock`, `mact_entries`, `mdb_lock`, `mdb_entries`, `mact_work`, `mact_queue`, `bridge_mask`, `ports`, and `data`, plus MACT prototypes and constants such as `NULL_VID`, `SPX5_MACT_PULL_DELAY`, and `PGID_CPU`.
- The register accessor helpers are the integration layer between generated register metadata and hardware MMIO. Their function signatures intentionally match the generated macro argument lists.
- Feature-gated integrations are visible through declarations and stubs, such as `sparx5_dcb_init()` returning zero when `CONFIG_SPARX5_DCB` is disabled.

## Risks

- `struct sparx5` is broad shared mutable state. Subsystems must respect the intended locks: `lock` for MAC registers, `queue_stats_lock` for stats queueing, `mact_lock` and `mdb_lock` for software table lists, TX/PTP spinlocks, and `ptp_lock` for PTP interface state.
- Register helper bounds checks are warnings, not hard failures. Incorrect generated macro arguments or target indexes can still produce invalid MMIO addresses after warning.
- `spx5_addr()` indexes `base[id + tinst]`; target IDs and target instances must match how `sparx5_create_targets()` populated `sparx5->regs[]`.
- Constants such as `SPX5_PORTS`, `SPX5_PORTS_ALL`, and PGID indexes are embedded into fixed arrays and bitmaps. Supporting silicon with different limits requires correct `sparx5_consts` and careful handling of compile-time fixed sizes.
- Many subsystem prototypes expose raw pointers to shared structures and hardware-facing IDs. Incorrect ordering during probe/remove can leave callbacks observing partially initialized or deinitialized state.

## Test and Build Signals

- A successful build validates that generated register macros match the inline accessor signatures and that every declared subsystem symbol is provided under the selected Kconfig options.
- Sparse or compiler warnings around address spaces, MMIO helpers, and structure declarations are important because this header centralizes `void __iomem *` handling.
- Runtime probe is an indirect test of `spx5_addr()` and `spx5_rd()/wr()/rmw()` because `sparx5_main.c` reads chip ID, initializes RAM, configures clocks, and starts subsystems through these helpers.
- Cross-configuration builds should cover `CONFIG_SPARX5_DCB` enabled and disabled, `CONFIG_LAN969X_SWITCH` enabled and disabled, and PTP/FDMA-capable paths because this header declares all of those integration surfaces.
- Subsystem-level tests should verify lock usage and lifetime assumptions around the shared fields in `struct sparx5`, especially workqueues, notifier blocks, and netdev-private `struct sparx5_port` instances.
