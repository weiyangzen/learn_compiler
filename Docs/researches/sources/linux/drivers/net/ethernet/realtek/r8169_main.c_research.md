# Research: sources/linux/drivers/net/ethernet/realtek/r8169_main.c

## Purpose

`r8169_main.c` is the main Linux PCI Ethernet driver body for Realtek RTL8169/RTL8168/RTL810x/RTL8125-family NICs. It binds PCI IDs to a `pci_driver`, identifies chip revisions, maps MMIO registers, initializes MAC hardware, registers the netdev and MDIO bus, handles open/close, transmit, receive, interrupts, NAPI polling, runtime/system power management, Wake-on-LAN, ethtool operations, firmware application, and chip-specific MAC startup sequences.

## Important APIs/Data Structures

- `struct rtl8169_private` is the per-adapter state container. It holds MMIO base, PCI/netdev/PHY pointers, MAC version, DASH/SFP state, NAPI object, TX/RX descriptor rings, DMA addresses, RX pages, TX skb metadata, firmware pointer/name, tally counters, work item flags, IRQ mask/vector, clock, OCP base, and feature flags.
- `struct TxDesc` and `struct RxDesc` are the hardware DMA descriptors. Their `opts1`, `opts2`, and `addr` fields encode ownership, first/last fragment markers, VLAN/checksum/TSO metadata, packet length, ring end, and DMA addresses.
- `struct ring_info` tracks the skb and length associated with each TX descriptor.
- `struct rtl8169_counters` and `struct rtl8169_tc_offsets` represent hardware tally counters and startup offsets used to report stats through `ndo_get_stats64` and ethtool statistics.
- `struct rtl_chip_info` tables map chip XID masks/values to `enum mac_version`, display names, and firmware names. `rtl8169_get_chip_version()` and `rtl8169_get_extended_chip_version()` select entries from these tables.
- `rtl_netdev_ops` wires the driver into the networking stack through `rtl_open`, `rtl8169_close`, `rtl8169_start_xmit`, `rtl8169_get_stats64`, feature handling, MTU changes, MAC address changes, ioctl, multicast filtering, and optional netpoll.
- `rtl8169_ethtool_ops` exposes registers, WoL, coalescing, EEE, pause stats/params, link settings, ring parameters, and driver statistics.
- `rtl8169_pci_driver` registers probe/remove/shutdown/power-management callbacks through `module_pci_driver()`.
- Register helper layers include direct `RTL_R*/RTL_W*` accesses, ERI helpers, EPHY helpers, MDIO helpers, MAC/PHY OCP helpers, CSI helpers, and wait-condition helpers based on `DECLARE_RTL_COND()`.

## Control Flow

Probe begins in `rtl_init_one()`. The driver allocates an Ethernet device, enables the PCI function, maps the first memory BAR, reads chip identity from `TxConfig` or extended config, selects `mac_version`, disables unsafe ASPM when needed, detects SFP/DASH state, initializes RX config, masks interrupts, performs early hardware initialization/reset, allocates an IRQ vector, initializes work and NAPI, reads or assigns the MAC address, sets netdev and ethtool capabilities, allocates coherent counter memory, registers an MDIO bus, registers the netdev, optionally initializes LEDs, and starts DASH support when present.

Device open runs through `rtl_open()`. It resumes runtime PM, allocates coherent TX and RX descriptor rings, fills RX descriptors with page-backed DMA buffers, requests firmware, requests the IRQ, connects the PHY with `r8169_phy_connect()`, calls `rtl8169_up()`, initializes counter offsets, and starts the netdev queue. Error paths unwind in reverse order by freeing IRQ, firmware, RX buffers, and DMA rings.

Startup is split between generic and revision-specific paths. `rtl8169_up()` starts DASH if needed, enables PCI bus mastering, initializes and resumes the PHY, calls `rtl8169_init_phy()`, enables NAPI/work, runs `rtl_reset_work()`, and starts the PHY. `rtl_hw_start()` disables ASPM/clock request around EPHY access, programs EEE timing, selects legacy RTL8169, RTL8125-like, or RTL8168-like startup, restores ASPM handling, writes descriptor addresses and RX/TX configuration, enables the chip, installs RX filter/features, and enables interrupts. `rtl_hw_config()` dispatches revision-specific MAC setup functions through a `mac_version` indexed array.

Transmit starts in `rtl8169_start_xmit()`. It checks descriptor availability, prepares VLAN/checksum/TSO options using either v1 or v2 descriptor encoding, maps the skb head and fragments with DMA, marks the last fragment and skb owner, timestamps the skb, issues memory barriers, gives the first descriptor to hardware, updates `cur_tx`, conditionally stops the queue, and rings the hardware doorbell. Completion is handled in `rtl_tx()` during NAPI polling, which reclaims descriptors no longer owned by hardware, unmaps DMA, consumes skbs, updates software TX stats, and wakes the queue when enough slots are available.

Receive is handled by `rtl_rx()` from `rtl8169_poll()`. It walks RX descriptors until hardware ownership is seen or the budget is reached, validates status, accounts RX errors, handles RXFCS/RXALL behavior, drops unsupported fragmented frames, allocates an skb, syncs and copies from the page-backed DMA buffer, sets checksum state and protocol, attaches VLAN tags, accounts multicast and RX stats, submits to GRO, and returns the descriptor to hardware with `rtl8169_mark_to_asic()`.

Interrupt handling is deliberately short. `rtl8169_interrupt()` reads event bits, rejects invalid/shared IRQs, schedules PCI recovery work on system errors for older chips, forwards link changes to phylib, disables interrupts, schedules NAPI, acknowledges events, and returns. `rtl8169_poll()` reclaims TX, processes RX, and re-enables interrupts after NAPI completion.

Shutdown paths converge on `rtl8169_down()` and `rtl8169_cleanup()`. Close stops the queue, stops PHY/link, updates counters, clears bus mastering, disables interrupts/RX, performs chip-specific stop waits, resets hardware, clears TX/RX resources, disconnects PHY, frees IRQ, and frees coherent rings. Runtime/system suspend and resume wrap this logic with rtnl locking, WoL programming, clock control, and runtime PM state transitions.

## Dependencies

- Linux PCI, netdev, NAPI, DMA mapping, SKB, phylib/MDIO, ethtool, runtime PM, clocks, firmware, VLAN, GRO, and workqueue APIs.
- Realtek shared headers and helpers declared outside this file, especially `r8169.h`, firmware helpers such as `rtl_fw_write_firmware()`/`rtl_fw_release_firmware()`, PHY configuration entry `r8169_hw_phy_config()`, LED helpers guarded by `CONFIG_R8169_LEDS`, and constants such as firmware names and `enum mac_version`.
- Hardware-defined MMIO, ERI, EPHY, OCP, CSI, and PHY register layouts encoded as enums, masks, and chip-specific magic values inside the file.
- The companion Realtek PHY driver must bind the PHY; `r8169_mdio_register()` rejects a PHY with no dedicated driver and reports that `realtek.ko` may need to be in initramfs.

## Integration Points

- PCI core integration is through the `rtl8169_pci_tbl` ID table and `rtl8169_pci_driver`.
- Network stack integration is through `net_device_ops`, NAPI, queue management, feature negotiation, stats, multicast filtering, VLAN acceleration, checksum offload, TSO, and GRO.
- PHY integration is through an internally registered MDIO bus, `phy_connect_direct()`, `phy_mac_interrupt()`, `phy_start()/phy_stop()`, EEE support, pause support, and link-change callback `r8169_phylink_handler()`.
- Firmware integration occurs through `rtl_request_firmware()`, `r8169_apply_firmware()`, and `rtl_release_firmware()`, with firmware selected from chip tables.
- Power integration includes system sleep callbacks, runtime suspend/resume/idle, Wake-on-LAN programming, DASH exceptions, clock handling, and PCI wake preparation at shutdown.
- User-visible diagnostics and controls are exposed through ethtool ops, netdev logs, PM behavior, LED classdev setup, and standard netdev ioctls.

## Risks

- The file contains extensive revision-specific register programming. Incorrect `mac_version` detection or an incomplete dispatch table entry can apply the wrong sequence to hardware.
- DMA descriptor ownership depends on `dma_wmb()`, `dma_rmb()`, `smp_wmb()`, and ordered updates to `cur_tx`/`dirty_tx`; changing these paths risks packet corruption or stuck queues.
- RX uses page-backed buffers but copies packet data into newly allocated skbs. Allocation failure paths must always return descriptors to hardware and maintain stats correctly.
- TX timeout recovery disables ASPM and may reset the PCI bus if MMIO reads fail; this is useful for recovery but disruptive if triggered incorrectly.
- Feature enablement is chip-sensitive. SG/TSO defaults are intentionally conservative for older or problematic revisions, and quirks disable offloads for certain packet shapes.
- Runtime PM and DASH/WoL interactions are subtle. Suspending a device while DASH or wake behavior is active can break manageability or wake support.
- Firmware and OCP base handling are coupled; `r8169_apply_firmware()` resets `tp->ocp_base` because firmware may leave it changed.

## Test/Build Signals

- A kernel build with the r8169 driver enabled should compile this file together with `r8169_phy_config.c`, firmware helper code, and optional LED support.
- Probe-time logs should show chip name, MAC address, XID, IRQ, jumbo capability when applicable, and DASH state when present.
- Functional signals include successful `ip link set <dev> up`, PHY link changes, packet TX/RX, no TX timeout warnings, stable NAPI interrupt processing, and correct carrier transitions.
- Ettool smoke tests should cover driver info, registers length/readout, statistics, EEE get/set, pause get/set, ring params, coalescing get/set, WoL get/set, and link settings.
- Runtime/system PM tests should exercise suspend/resume, runtime idle/resume, Wake-on-LAN, and shutdown MAC restoration.
- Stress signals should include TSO/checksum/VLAN traffic, small UDP/PTP-shaped packets on RTL8125 revisions, jumbo MTU changes, multicast/promiscuous mode changes, and error-free descriptor reclaim under load.
