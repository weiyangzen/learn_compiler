# Research: sources/linux/drivers/net/ethernet/renesas/ravb_main.c

## Purpose
`ravb_main.c` is the main platform driver for Renesas Ethernet AVB and GBETH MAC/DMAC hardware. It owns device-tree probe, reset and clock handling, MMIO access, MDIO/PHY setup, DMA descriptor rings, RX/TX datapath, interrupts, NAPI, ethtool, hardware timestamp configuration, WOL, runtime/system PM, and the variant capability table.

## Important APIs and Data Structures
- Platform binding uses `ravb_match_table`, `ravb_driver`, `ravb_probe()`, `ravb_remove()`, and `module_platform_driver()`.
- `struct ravb_hw_info` instances (`ravb_gen2_hw_info`, `ravb_gen3_hw_info`, `ravb_gen4_hw_info`, `ravb_rzv2m_hw_info`, `gbeth_hw_info`) select callbacks, queue count, descriptor format, feature masks, interrupt style, PTP support, WOL, and checksum support.
- Netdevice hooks are in `ravb_netdev_ops`; ethtool hooks are in `ravb_ethtool_ops`.
- Ring management uses descriptor base address table (`desc_bat`), per-queue RX/TX descriptor rings, page pools, `tx_skb[]`, queue indices, and `ravb_ring_init()/ravb_ring_free()/ravb_ring_format()`.
- MDIO integration uses a bitbang `mdiobb_ctrl` with `bb_ops`, `ravb_mdio_init()`, and `ravb_mdio_release()`.
- Synchronization relies heavily on `priv->lock` around MMIO, IRQ, TX, PTP, and reset-sensitive operations.

## Control Flow
Probe validates device-tree instantiation, gets reset control, selects `ravb_hw_info`, allocates a multi-queue netdevice, deasserts reset, requests IRQs according to single or multi-IRQ capability, gets clocks, enables runtime PM, maps MMIO, initializes private state, parses PHY mode and delay properties, computes GTI timing, allocates the descriptor base table, enters config mode, reads or randomizes the MAC address, registers MDIO, returns to reset mode, adds NAPI, optionally enables software IRQ coalescing, registers the netdevice, and enables wakeup capability.

Open enables NAPI, resumes the device, enters config mode, applies delay settings, writes the descriptor base table address, initializes DMAC rings, initializes E-MAC, programs GTI, starts PTP when supported, connects and starts PHY, then starts TX queues. TX enters `ravb_start_xmit()`, validates GBETH checksum offload constraints, maps one or two descriptors depending on alignment requirements, optionally tracks timestamp skb tags on the NC queue, writes descriptor types with DMA barriers, rings the queue in `TCCR`, updates indices, and stops the subqueue if near full. RX is dispatched through `info->receive()` to the R-Car or GBETH receive functions.

Interrupt handling uses either `ravb_interrupt()` or split handlers. It runtime-PM checks the device, reads `ISS`, handles timestamp FIFO updates, queue RX/TX IRQs, E-MAC status, errors, and gPTP interrupts, then schedules NAPI per queue. `ravb_poll()` clears RX/TX status, processes RX, frees TX descriptors, updates error stats, completes NAPI, and unmasks queue interrupts. Close stops queues, PHY, PTP, DMA, interrupts, NAPI, and rings; timeout work tries a controlled stop/reinit under RTNL.

## Dependencies
The driver depends on platform devices, device tree, reset controllers, clocks, runtime PM, MDIO bitbang, PHYLIB, netdevice/NAPI, page-pool, DMA mapping, PTP support through `ravb_ptp.c`, ethtool, WOL, and kernel endian/bitfield helpers. It includes `ravb.h` for all hardware definitions and shared private structures.

## Integration Points
Device tree compatible strings select hardware variants. The netdevice core uses `ravb_netdev_ops` for packet flow and configuration. PHYLIB connects through MDIO or fixed-link nodes. Ettool exposes stats, ring sizing, timestamping, link settings, features, and WOL. `ravb_ptp_init()/stop()/interrupt()` integrate hardware PTP. Runtime and system PM integrate with clocks, reset, WOL, and netdevice state.

## Risks
The main risks are descriptor lifetime and DMA ordering, especially the aligned two-descriptor TX path and RX page-pool refill. Multi-IRQ variants depend on exact named IRQ resources and correct mask/unmask register choices. Capability mismatches in `ravb_hw_info` can break queue count, checksum, PTP, WOL, or interrupt behavior. Timeout and ring resize paths stop and rebuild hardware while coordinating NAPI, IRQs, PTP, and RTNL; partial failures can leave queues detached or DMA still active. Runtime PM checks in interrupt and stats paths must avoid accessing powered-down registers.

## Test and Build Signals
Build signals include successful `CONFIG_RAVB` compilation with `ravb_ptp.o` linked. Runtime signals include probe for each compatible, MDIO registration, PHY link changes, TX/RX on BE and NC queues, NAPI interrupt moderation, ethtool stats and ring resizing, checksum feature toggles on GBETH and R-Car paths, hardware timestamp configuration, PTP registration, WOL suspend/resume, runtime PM clock gating, TX timeout recovery, and clean remove without page-pool, DMA, IRQ, or reset warnings.
