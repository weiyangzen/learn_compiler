# Research: sources/linux/drivers/net/ethernet/tundra/tsi108_eth.c

## Purpose
- Implements the Tundra TSI108 gigabit Ethernet platform driver, including platform probe/remove, MMIO mapping, MAC/PHY initialization, RX/TX descriptor rings, NAPI interrupt handling, MII/ethtool operations, multicast filtering, statistics carry handling, and timer-driven PHY/RX refill checks.

## Important APIs/Data Structures
- `struct tsi108_prv_data` stores MMIO bases, platform/netdev state, NAPI, PHY metadata, timer, RX/TX ring indices and skb arrays, DMA addresses, stats/carry state, multicast hash, locks, MII info, and platform device pointer.
- RX/TX ring sizes are fixed at `TSI108_RXRING_LEN` and `TSI108_TXRING_LEN` of 256 descriptors; RX buffers are 1536 bytes.
- `tsi108_netdev_ops` supplies open/close, start_xmit, set_rx_mode, get_stats, MII ioctl, MAC address setting, and address validation.
- `tsi108_ethtool_ops` exposes link state and MII-backed link settings.
- `tsi_eth_driver` registers a platform driver named `tsi-ethernet`.

## Control Flow
- Probe reads platform `hw_info`, allocates an Ethernet netdev, maps normal and PHY register banks, initializes `mii_if`, saves PHY/IRQ/platform data, resets Ethernet/PHY, reads or synthesizes MAC address, initializes MAC registers, registers the netdev, and stores driver data.
- Open requests the IRQ, allocates coherent RX/TX descriptor rings, fills RX descriptors/skbs, initializes ring indices and hardware queue pointers, initializes the PHY, enables NAPI and the periodic timer, starts RX, unmasks relevant interrupts, enables MAC RX/TX, and starts the queue.
- TX validates link state and ring capacity, maps skb head/fragments into descriptors, marks SOF/EOF/interrupt bits, advances the ring, reclaims completed descriptors, restarts TX if the hardware queue is idle, and stops/wakes the queue based on free descriptors.
- IRQ handling reads/masks interrupt status, services TX completions/errors, schedules RX NAPI for RX events, handles SFN/stat-carry interrupts, and acknowledges status bits.
- NAPI completes RX descriptors, refills RX buffers within budget, handles RX errors/overruns, records pending work if budget is exhausted, and unmasks RX interrupts when done.
- A timer calls `tsi108_check_phy()` and `tsi108_check_rxring()` every half-second to compensate for lack of PHY-change interrupts and to recover from RX low-memory shrinkage.

## Dependencies
- Depends on platform data type `hw_info` and TSI108 constants/macros from `<asm/tsi108.h>` and local `tsi108_eth.h`.
- Uses Linux platform driver, netdev/NAPI, DMA coherent/mapping APIs, MII helpers, ethtool, CRC32 multicast hashing, timers, spinlocks, and interrupt handling.
- Uses big-endian MMIO access macros from the local header for normal and PHY register windows.

## Integration Points
- Built from `CONFIG_TSI108_ETH` via the local Makefile and binds to platform devices with `.driver.name = "tsi-ethernet"` and module alias `platform:tsi-ethernet`.
- Platform data supplies register addresses, PHY register bank address, PHY ID/type, and IRQ number.
- MII helpers back ethtool link settings and `ndo_eth_ioctl`; the timer updates MAC duplex/speed registers based on negotiated PHY state.
- Multicast/promiscuous mode programs the hardware RX config and multicast hash table from netdev address lists.

## Risks
- Some RX paths use physical/DMA addresses inconsistently: open initializes RX descriptors with `virt_to_phys()` while refill uses `dma_map_single()`, which is architecture-sensitive.
- TX completion frees skbs but does not visibly unmap DMA mappings in `tsi108_complete_tx()`, so DMA mapping lifetime should be reviewed with the descriptor ABI and platform DMA model.
- Link and PHY management are polling-based; timer cancellation, `phy_lock`, and netdev up/down races are important.
- RX ring refill under memory pressure deliberately allows a smaller active ring; recovery depends on later NAPI/timer scheduling.
- The driver manually maintains high bits for hardware statistics via carry interrupts, so missed carry handling can corrupt long-running stats.

## Test/Build Signals
- Build requires `CONFIG_TSI108_ETH` and TSI108 platform headers; module metadata should produce `tsi108_eth` with alias `platform:tsi-ethernet`.
- Probe success logs `Tsi108 Gigabit Ethernet` and the MAC address; failures mention missing platform data, MMIO map failure, invalid MAC address, or netdev registration failure.
- Runtime signals include successful IRQ allocation on open, link-up/down messages from the timer path, ethtool/MII link settings, RX/TX packet movement, multicast hash programming, and stable stats across counter carries.
- Error signals include RX/TX error register logs, SFN errors, transmit while link/PHY down, full TX ring messages, and timeout logs from stop/reset/MII/TBI operations.
