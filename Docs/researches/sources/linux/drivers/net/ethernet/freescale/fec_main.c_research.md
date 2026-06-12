# Research: sources/linux/drivers/net/ethernet/freescale/fec_main.c

## Purpose

`fec_main.c` is the main platform netdev driver for NXP/Freescale FEC/ENET MACs across ColdFire and i.MX-style SoCs. It handles platform probe/remove, DMA descriptor ring setup, Tx/Rx datapaths, NAPI interrupt mitigation, MDIO/phylib integration, ethtool controls, XDP/AF_XDP support, timestamp hooks into `fec_ptp.c`, wake-on-LAN, and suspend/runtime power management.

## Important APIs/data structures

- `struct fec_devinfo` and the `fec_*_info` tables map OF compatible strings to `FEC_QUIRK_*` capability/workaround masks.
- Netdev operations are provided by `fec_netdev_ops`: open/stop, transmit, queue selection, multicast filtering, MAC address change, MTU change, PHY ioctl, feature toggling, BPF/XDP, AF_XDP wakeup, and hardware timestamp get/set.
- Ettool operations expose register dumps, coalescing, pause, stats, timestamp info, WoL, EEE, link settings, and self-test hooks.
- Tx queues use `struct fec_enet_priv_tx_q`, descriptor status bits, SKB/GSO/TSO helpers, DMA mapping, optional bounce buffers, XDP frame metadata, and AF_XDP pool descriptors.
- Rx queues use page pool or XSK buffer pools, `xdp_rxq_info`, enhanced descriptor offloads, NAPI GRO, XDP actions, and AF_XDP zero-copy flow.
- `fec_enet_private` stores all device state and is allocated with optional ethtool stat storage.

## Control flow

- Probe flow: `fec_probe()` reads queue counts and match-data quirks, allocates a multiqueue netdev, maps registers, reads DT/platform PHY and MAC properties, gets clocks/regulator, enables runtime PM, resets PHY, initializes PTP when enhanced descriptors are available, calls `fec_enet_init()` for descriptor rings/netdev ops/NAPI/features, requests IRQs, initializes MDIO, sets MTU limits and rx shift, registers the netdev, and arms timeout work.
- Open flow: `fec_enet_open()` resumes runtime PM, selects default pins, enables clocks, allocates Rx/Tx buffers, calls `fec_restart()` to program MAC/rings, connects and starts the PHY, enables NAPI, starts Tx queues, and configures wake capability.
- Tx flow: `fec_enet_start_xmit()` selects the mapped queue, submits either TSO (`fec_enet_txq_submit_tso()`) or normal SKB (`fec_enet_txq_submit_skb()`), maps buffers into descriptors, sets enhanced checksum/timestamp/AVB bits when needed, advances the ring, triggers TDAR, and stops the netdev queue when free descriptors drop below thresholds. Completion happens in NAPI through `fec_enet_tx_queue()`, which unmaps/free SKBs, XDP frames, pages, or XSK buffers and updates stats.
- Rx flow: `fec_enet_rx_napi()` polls events and calls `fec_enet_rx()`. Each queue chooses AF_XDP zero-copy, XDP page-pool, or plain SKB receive. Rx code validates descriptor errors, replaces the hardware buffer first, syncs DMA, builds SKBs or runs XDP actions, restores descriptor ownership, and reactivates the Rx ring.
- Interrupt flow: `fec_enet_interrupt()` collects events excluding MDIO, disables MAC interrupts, and schedules NAPI. NAPI drains Tx/Rx and re-enables `FEC_DEFAULT_IMASK` on completion.
- Link/PHY flow: `fec_enet_mii_init()` creates/registers the MDIO bus and Clause 22/45 callbacks; `fec_enet_mii_probe()` attaches PHYs or fixed PHY; `fec_enet_adjust_link()` restarts or stops the MAC on link, duplex, or speed changes.
- Stop/close/remove flow: close stops PHY/NAPI/queues, stops MAC, disconnects PHY, snapshots stats, disables clocks/PM QoS, and frees buffers; remove unregisters netdev, MDIO, PTP, clocks, fixed-link, descriptors, and netdev memory.
- Power flow: system suspend detaches netdev, optionally arms magic-packet wake, enters stop mode, masks IRQs, disables clocks/regulator; resume reverses that and restarts MAC/PHY. Runtime PM gates AHB/IPG clocks for MDIO autosuspend.

## Dependencies

- Includes broad kernel networking, DMA, page pool, XDP/AF_XDP, phylib/MDIO, ethtool, PM runtime, clocks, regulators, GPIO, pinctrl, OF, regmap, i.MX SCU and cpuidle headers.
- Depends on `fec.h` for register/descriptor/state definitions and on `fec_ptp.c` for PTP helper implementations.
- Uses device tree properties such as compatible strings, `phy-handle`, fixed-link, queue counts, RGMII delay, `fsl,magic-packet`, `fsl,stop-mode`, and MDIO child properties.

## Integration points

- Platform driver name is `"fec"` with OF compatibles for i.MX25/27/28/6/8, MVF600, and S32V234 variants.
- Registers a Linux netdev with multiqueue support, phylib link management, ethtool operations, NAPI, BPF/XDP, AF_XDP zero copy, and hardware timestamp hooks.
- Shares enhanced descriptor timestamping and clock state with `fec_ptp.c`.
- Uses MDIO bus registration to expose PHY devices and supports shared single-MDIO behavior on i.MX28-style dual FEC setups.
- Integrates with system PM, runtime PM, wake IRQs, pinctrl sleep/default states, optional PHY regulator, and i.MX stop-mode controls.

## Risks

- Descriptor ownership ordering is memory-barrier-sensitive. Missing `wmb`, `rmb`, or `dma_wmb` ordering can race hardware.
- Quirk coverage is central; wrong compatible data can select the wrong MDIO mode, descriptor type, reset behavior, coalescing registers, RACC alignment, AVB queues, or erratum workaround.
- XDP/AF_XDP paths replace Rx queue objects while NAPI is stopped and RCU synchronized; mistakes can leak page pools/XSK buffers or leave stale DMA mappings.
- Tx ring accounting treats empty and full rings through descriptor ownership plus `dirty_tx`/`cur`; threshold or wrap errors can deadlock queues.
- PTP state must be saved/restored across MAC resets when enhanced descriptors are enabled.
- Runtime PM and clock gating require avoiding register access while the device is suspended; several paths explicitly resume before MDIO or ethtool register reads.

## Test/build signals

- Build coverage should include OF and non-OF reset paths, `CONFIG_M5272`, XDP/AF_XDP, page-pool stats, PTP, runtime PM, and multi-queue quirks where possible.
- Runtime probe signals include successful clock/regulator setup, `fec_enet_init()`, IRQ requests, MDIO registration, `register_netdev()`, and optional PHC registration log.
- Datapath signals include no Tx timeout dumps, no DMA mapping errors, NAPI progress, ethtool hardware stats increasing, and stable link-change restarts.
- Feature validation points: `ethtool -S`, `ethtool -c/-C`, pause/EEE/WoL controls, hardware timestamp configuration, XDP attach/remove, AF_XDP pool setup, MTU change while down, and suspend/resume with and without WoL.
