# Research: sources/linux/drivers/net/ethernet/sun/sungem.c

## Purpose

`sungem.c` implements the Sun GEM PCI Gigabit Ethernet driver, including support for Sun GEM/RIO GEM and several Apple GMAC variants. It provides PCI probe/remove, DMA ring setup, NAPI RX/TX processing, MAC/PCS/MII PHY management, link negotiation and fallback, multicast filtering, ethtool and MII ioctl support, Wake-on-LAN for Apple hardware, reset recovery, and suspend/resume handling.

## Important APIs and Data Structures

- `gem_pci_tbl` lists supported Sun and Apple PCI device IDs and is exported through `MODULE_DEVICE_TABLE`.
- MII/MDIO helpers (`__sungem_phy_read()`, `__sungem_phy_write()`, `_sungem_phy_read()`, `_sungem_phy_write()`, `sungem_phy_read()`, `sungem_phy_write()`) access PHY registers through the GEM MIF frame register.
- Interrupt control helpers `gem_enable_ints()` and `gem_disable_ints()` mask/unmask GEM global interrupts around NAPI.
- Power/cell helpers `gem_get_cell()` and `gem_put_cell()` integrate with Apple PowerMac feature calls when present.
- Netif helpers `gem_netif_stop()` and `gem_netif_start()` coordinate NAPI and TX queue state.
- Reset and workqueue state is managed with `gem_schedule_reset()` and `gem_reset_task()`.
- Interrupt subhandlers cover PCS link status (`gem_pcs_interrupt()`), TX MAC errors/counters (`gem_txmac_interrupt()`), RX MAC overflow/recovery (`gem_rxmac_interrupt()` and `gem_rxmac_reset()`), MAC pause accounting (`gem_mac_interrupt()`), MIF events (`gem_mif_interrupt()`), and PCI errors (`gem_pci_interrupt()`).
- Data path functions include `gem_start_xmit()`, `gem_tx()`, `gem_rx()`, `gem_post_rxds()`, and `gem_poll()`.
- Hardware setup functions include `gem_reset()`, `gem_init_rings()`, `gem_init_phy()`, `gem_init_dma()`, `gem_init_mac()`, `gem_init_pause_thresholds()`, `gem_check_invariants()`, and `gem_reinit_chip()`.
- Link management uses `gem_begin_auto_negotiation()`, `gem_set_link_modes()`, `gem_mdio_link_not_up()`, and `gem_link_timer()`.
- Lifecycle functions include `gem_do_start()`, `gem_do_stop()`, `gem_open()`, `gem_close()`, `gem_suspend()`, `gem_resume()`, `gem_init_one()`, and `gem_remove_one()`.
- User-facing configuration uses `gem_ethtool_ops`, `gem_netdev_ops`, `gem_ioctl()`, `gem_change_mtu()`, `gem_set_mac_address()`, `gem_set_multicast()`, and Wake-on-LAN getters/setters.

## Control Flow

Probe flow:

1. `gem_init_one()` enables the PCI device, sets bus mastering, selects 64-bit DMA for Sun GEM when possible and otherwise falls back to 32-bit DMA.
2. It allocates an Ethernet netdevice, requests PCI regions, initializes private `struct gem` state, sets up the link timer and reset work, maps MMIO registers, records an Open Firmware node on SPARC/PowerMac, enables Apple WOL capability when relevant, powers the cell, resets the chip, initializes the PHY abstraction, checks hardware invariants, allocates the coherent descriptor block, obtains the MAC address, installs netdev/NAPI/ethtool ops and feature flags, registers the netdevice, then releases the cell until open.

Open/start flow:

1. `gem_open()` powers/enables the device when present and calls `gem_do_start()`.
2. `gem_do_start()` sets PCI master, calls `gem_reinit_chip()`, requests IRQ, attaches the netdevice, starts NAPI/TX queue, and calls `gem_init_phy()`.
3. `gem_reinit_chip()` resets the chip, disables interrupts, initializes rings, pause thresholds, DMA, and MAC.
4. `gem_init_phy()` configures MIF/PCS mode, resets/probes MII PHYs or initializes PCS/SERDES, sets carrier down, and starts auto-negotiation through the link timer.
5. When `gem_link_timer()` detects link up, `gem_set_link_modes()` programs duplex, speed, XIF, carrier extension, pause behavior, slot time, then starts DMA and enables interrupts.

Transmit flow:

1. `gem_start_xmit()` validates free descriptors, computes hardware checksum offload control when needed, maps the skb head and fragments, writes TX descriptors with appropriate SOF/EOF/INTME bits, advances `tx_new`, stops the queue if space is low, and kicks `TXDMA_KICK`.
2. `gem_interrupt()` disables interrupts and schedules NAPI.
3. `gem_poll()` calls `gem_tx()`, which walks completed descriptors up to the hardware-reported TX completion index, handles multi-fragment completion carefully, unmaps DMA pages, updates stats, frees skbs, advances `tx_old`, and wakes the queue when enough descriptors are free.

Receive flow:

1. `gem_init_rings()` allocates aligned RX skbs sized from MTU/VLAN needs, maps them for DMA, fills RX descriptors, and clears TX descriptors.
2. `gem_rx()` processes RX descriptors whose ownership returned to software, bounded by NAPI budget and ring size. It checks a hardware completion register to avoid racing partial descriptor writeback.
3. Bad or too-short packets update drop/error stats and are reposted. Large packets swap in a new mapped skb; small packets are copied into a compact skb while reusing the original DMA buffer.
4. Optional RX checksum completion is recorded in the skb, the protocol is set, and packets are delivered through `napi_gro_receive()`.
5. `gem_post_rxds()` reposts fresh descriptors in groups of four and kicks RX DMA.

Interrupt and recovery flow:

1. `gem_interrupt()` reads `GREG_STAT`, stores it in `gp->status`, disables interrupts, and schedules NAPI.
2. `gem_poll()` handles abnormal bits first through `gem_abnormal_irq()`. Some conditions update stats only; serious RX tag, RX MAC, PCS, MIF, or PCI errors schedule `gem_reset_task()`.
3. `gem_rxmac_reset()` attempts a localized RX MAC/DMA reset after RX FIFO overflow. If any step times out or ring state is invalid, the full reset task is requested.
4. `gem_reset_task()` runs under `rtnl_lock()`, stops timer/NAPI/TX, reinitializes hardware and rings, restores link modes when already up, restarts NAPI/TX, and restarts link negotiation or polling.

Stop/PM flow:

1. `gem_close()` calls `gem_do_stop()`, disables the PCI device, and drops the cell unless WOL keeps it needed.
2. `gem_do_stop()` stops NAPI/TX, disables interrupts, deletes the link timer, clears pending reset state, stops DMA, resets when not preserving WOL, cleans rings, frees IRQ, and shuts down or configures the PHY/WOL path.
3. `gem_suspend()` detaches the netdevice, records WOL state, stops the device, and powers down the cell when WOL is not active.
4. `gem_resume()` re-enables the cell, restarts the device, balances the WOL-held cell reference, and reattaches state.

## Dependencies

The file depends on Linux PCI, DMA mapping, netdevice, NAPI, skb, ethtool, MII ioctl, CRC, workqueue, VLAN, random, Wake-on-LAN, power-management, and module APIs. It includes `linux/sungem_phy.h` for PHY definitions and operations and `"sungem.h"` for register definitions, descriptor layouts, ring macros, private state, and link-state values.

Platform-specific dependencies are conditional: SPARC uses Open Firmware/idprom/prompt data, and PowerMac uses `pmac_call_feature()` to enable GMAC clocks and reset PHYs.

## Integration Points

- PCI driver integration: `gem_driver` binds supported PCI IDs through `module_pci_driver()`.
- Netdevice integration: `gem_netdev_ops` supplies open, stop, start_xmit, stats, multicast, MII ioctl, tx_timeout, MTU change, address validation, and MAC address setting.
- NAPI integration: `netif_napi_add()` wires `gem_poll()` to IRQ-driven interrupt masking/unmasking.
- Ethtool integration: driver info, link state, link settings get/set, nway reset, message level, and WOL.
- PHY integration: `sungem_phy_probe()` and PHY ops provide MII autoneg, forced mode, polling, init, suspend, and link reads; PCS/SERDES paths are handled directly through GEM PCS registers.
- DMA integration: coherent init block for descriptors plus streaming page mappings for skb heads/fragments and RX buffers.
- Power integration: PCI suspend/resume, Apple GMAC cell enable/disable, and WOL programming.
- Firmware/MAC address integration: Open Firmware `local-mac-address`, SPARC `idprom`, Apple OF node, or PCI ROM VPD/random fallback on non-OBP systems.

## Risks

- Several DMA mappings are not checked with mapping-error helpers before descriptors are exposed to hardware.
- Link management is complex, with autonegotiation, forced fallback, retry-after-fallback, PCS/SERDES handling, and reset scheduling interleaved through a timer.
- RX MAC overflow recovery is partial and timeout-sensitive; failure escalates to full reset.
- NAPI, reset work, link timer, suspend/resume, and rtnl locking interact closely. Ordering mistakes can race reset, open/close, PM, or TX.
- `gem_get_stats()`, multicast changes, MTU changes, and MAC address updates guard against powered-down hardware with `netif_device_present()` and `cell_enabled`; missing such checks in new paths could access disabled registers.
- Jumbo MTU support is explicitly disabled despite dead code for 9000-byte MTUs; enabling it would require more validation.
- Platform conditionals mean behavior differs across Sun PCI GEM, Sun RIO GEM, and Apple GMAC devices.
- The RX error check uses descriptor status bits and length fields; incorrect interpretation can misclassify packets or checksums.

## Test and Build Signals

- Build signals: successful compilation with `sungem.h`, `linux/sungem_phy.h`, PCI, NAPI, ethtool, and platform-specific conditional headers.
- Probe signals: PCI enable succeeds, DMA mask selection succeeds, MMIO maps, invariants validate FIFO/PHY type, coherent descriptor block allocates, MAC address resolves, and the netdevice registers.
- Open/link signals: IRQ request succeeds, rings initialize, PHY probe or PCS init runs, carrier transitions are logged, and DMA starts after link-up.
- Traffic signals: `gem_start_xmit()` kicks descriptors, NAPI reclaims TX completions, RX packets arrive through GRO, checksum offload state is set when enabled, and queue stop/wake behavior follows descriptor availability.
- Recovery signals: TX timeout schedules reset, RX overflow either performs local RX reset or full reset, PCI errors are logged and reset, and reset work restores link/rings without leaks.
- PM/WOL signals: suspend with WOL programs magic-packet registers and preserves cell power; suspend without WOL powers down cleanly; resume restarts open devices and rebalances cell references.
