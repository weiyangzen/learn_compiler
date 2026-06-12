# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-dev.c

## Purpose

This file is the hardware programming layer for AMD XGBE. It implements the `struct xgbe_hw_if` callbacks that configure DMA, MTL queues, MAC features, XPCS/MDIO access, RSS, VXLAN, VLAN filtering, flow control, DCB, descriptors, MMC statistics, interrupts, TX/RX enablement, power transitions, and loopback.

## Important APIs/Data Structures

- `xgbe_init_function_ptrs_dev()` publishes the hardware interface by assigning callbacks in `struct xgbe_hw_if`.
- Descriptor programming functions include `xgbe_tx_desc_init`, `xgbe_rx_desc_init`, `xgbe_tx_desc_reset`, `xgbe_rx_desc_reset`, `xgbe_dev_xmit`, `xgbe_dev_read`, `xgbe_tx_complete`, `xgbe_is_last_desc`, and `xgbe_is_context_desc`.
- Hardware configuration functions cover coalescing, PBL/OSP, store-and-forward and thresholds, RX buffer size, TSO, split header, RSS key/table programming, VXLAN port/offload, pause/PFC flow control, VLAN stripping/filtering/hash, MAC address filters, jumbo mode, MAC speed, MMC counters, and interrupt enable/disable.
- XPCS/MDIO access is abstracted through v1, v2, and v3 accessors selected by `pdata->vdata->xpcs_access`; v3 uses AMD SMN access and handles 16-bit fields inside 32-bit SMN reads.
- DCB state is represented by `pdata->ets`, `pdata->pfc`, `q2tc_map`, `prio2q_map`, `pfcq`, FIFO thresholds, and `num_tcs`.

## Control Flow

- Device initialization in `xgbe_init()` flushes TX queues, configures DMA bus/cache/coalescing/buffer/TSO/RSS, initializes TX/RX descriptors, enables DMA interrupts, configures MTL scheduling/queue mapping/FIFOs/DCB, configures MAC address/filtering/jumbo/flow control/speed/checksum/VLAN/MMC, and enables MAC/ECC interrupts.
- TX descriptor submission in `xgbe_dev_xmit()` optionally emits a context descriptor for changed TSO MSS or VLAN tag, programs the first and subsequent normal descriptors, sets checksum/TSO/VLAN/PTP/VXLAN bits, updates packet accounting, uses memory barriers, gives ownership to hardware, and rings the DMA tail pointer unless `xmit_more` defers it.
- RX descriptor parsing in `xgbe_dev_read()` checks OWN, handles timestamp context descriptors, records first/last/context-next state, extracts split header length, RSS hash, packet length, checksum/VXLAN/VLAN status, maps hardware error codes to packet flags, and updates per-queue extended stats.
- XPCS reads/writes compute MMD addressing and platform-specific window offsets, then use either APB3-style MMIO windows, v2 16-bit windowing with `xpcs_lock`, or v3 SMN-backed access.
- Flow-control setup calculates queue thresholds from MTU, FIFO size, pause/PFC policy, and PFC delay, then programs MTL and MAC pause/PFC registers.
- TX disable waits for DMA descriptor completion when link is up, stops DMA channels, drains MTL TX queues, disables queues, and disables MAC TX. RX disable turns off MAC RX, drains RX queues, disables queue mapping, and stops RX DMA channels.

## Dependencies

- `xgbe-common.h` supplies nearly all register offsets, field masks, and access macros.
- `xgbe.h` supplies the private data, channel, ring, packet, hardware feature, MMC, descriptor, and callback structures.
- Kernel networking and hardware helpers include PHY speed constants, MDIO constants, clocks, CRC/hash helpers, PCI diagnostics, DMA barriers, workqueue-visible state bits, and netdev feature flags.
- AMD SMN access from `xgbe-smn.h` is used by the v3 XPCS path.
- Timestamp helpers such as `xgbe_get_rx_tstamp()` are called from descriptor parsing and are implemented in related XGBE files.

## Integration Points

- `xgbe-drv.c` calls these callbacks through `pdata->hw_if` for open/start/stop, xmit, NAPI polling, feature toggles, VLAN changes, DCB setup, coalescing, powerdown/powerup, restart, and stats.
- `xgbe-desc.c` prepares descriptor memory and buffer mappings that these routines program into hardware descriptor fields.
- `xgbe-dcb.c` stores ETS/PFC policy that is consumed here to configure MTL DWRR/SP scheduling, priority maps, PFC queues, FIFO partitioning, and flow control.
- PHY, MDIO, PTP, I2C, debugfs, ethtool, and platform code integrate through the hardware interface callbacks and shared register-access macros.

## Risks

- Register sequencing is hardware-sensitive. TX/RX stop/start ordering, descriptor ownership barriers, queue drain polling, and double-reset behavior are all required to avoid stuck DMA or stale interrupts.
- The TX disable path intentionally skips completion waits when link is down. This avoids hangs but relies on the driver cleanup path to reclaim abandoned descriptors without counting them as transmitted.
- XPCS v3 SMN access has platform-specific offset and halfword extraction rules; using the wrong mapping can read or write the wrong PCS register.
- DCB FIFO and PFC threshold calculations depend on MTU, FIFO capacity, queue count, and PFC delay. Bad calculations can break lossless behavior or disable flow control on small queues.
- RSS programming is serialized by `rss_mutex` and waits on a hardware busy bit; timeouts or concurrent feature changes can leave RSS disabled.
- Descriptor parsing must distinguish checksum errors, tunneled checksum errors, VLAN tag indications, context descriptors, and multi-descriptor packets correctly to avoid bad skb metadata.

## Test/Build Signals

- Build signal: `xgbe_init_function_ptrs_dev()` must assign every expected `struct xgbe_hw_if` member with matching signatures.
- Initialization signal: successful `ndo_open` should run `xgbe_init()` without TX flush, RSS, descriptor, interrupt, or MAC configuration failures.
- TX/RX signal: traffic with checksum offload, TSO, VLAN tags, fragmented skbs, RSS, VXLAN, and PTP timestamps exercises the descriptor programming/parsing paths.
- Stop/restart signal: link-down shutdown, TX timeout restart, MTU change restart, and close/open loops should not hang in DMA/MTL drain loops or leak descriptors.
- DCB signal: ETS/PFC changes should update TC scheduling, FIFO allocation, pause/PFC registers, and netdev TC mappings while preserving traffic.
- Stats signal: `ndo_get_stats64` and MMC interrupt handling should monotonically accumulate hardware counters without counter-width regressions.
