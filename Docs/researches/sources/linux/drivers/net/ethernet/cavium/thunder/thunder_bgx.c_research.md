# Research: sources/linux/drivers/net/ethernet/cavium/thunder/thunder_bgx.c

## Purpose
This file implements the Cavium Thunder BGX/RGX MAC driver. It discovers BGX PCI devices, maps MAC registers, determines LMAC layout and modes configured by firmware, initializes SGMII/QSGMII/RGMII and XAUI/XFI/XLAUI/KR MAC blocks, discovers PHYs through ACPI or Device Tree, manages link polling and PHY callbacks, exports link/MAC/filter/PFC/stats controls to NIC PF/VF code, and handles BGX TX underflow interrupts.

## Important APIs/Data Structures
- `struct bgx` tracks one BGX/RGX instance, including PCI device, register base, BGX ID, LMAC array, maximum LMAC count, and DLM/RGX flags.
- `struct lmac` tracks per-MAC state: MAC address, LMAC mode, lane mapping, training/autoneg flags, link state, PHY device, dummy netdevice, link polling workqueue, and DMAC filter tracking.
- `struct dmac_map` tracks one destination MAC filter and the VF bitmap using it.
- Exported APIs include `bgx_get_map`, `bgx_get_lmac_count`, `bgx_get_lmac_mac`, `bgx_set_lmac_mac`, `bgx_get_lmac_link_state`, `bgx_set_dmac_cam_filter`, `bgx_set_xcast_mode`, `bgx_reset_xcast_mode`, `bgx_lmac_rx_tx_enable`, `bgx_config_timestamping`, `bgx_lmac_get_pfc`, `bgx_lmac_set_pfc`, `bgx_lmac_internal_loopback`, `bgx_get_rx_stats`, and `bgx_get_tx_stats`.
- `bgx_driver` binds the Thunder BGX and RGX PCI IDs and supplies probe/remove.

## Control Flow
Probe allocates `struct bgx`, enables PCI with managed resources, maps the configuration BAR, sets the platform-specific maximum BGXs per node, assigns the BGX ID from PCI resource address or uses the RGX slot, initializes XCV hardware for RGX, marks DLM cases from subsystem IDs, reads firmware-provided LMAC modes and lane mappings, allocates dummy netdevices for each LMAC, initializes PHY information from ACPI or OF, initializes global BGX hardware, registers the TX underflow interrupt, and enables each LMAC.

LMAC enable chooses SGMII-like or XAUI-like initialization based on the LMAC type. SGMII setup programs GMI thresholds, jabber length, PCS reset/autoneg behavior, optional PHY autoneg wait, and QSGMII disparity handling. XAUI/XFI/XLAUI/KR setup resets SPU, clears interrupts, configures training and autoneg advertisement, appends FCS, sets pause/PFC defaults, configures thresholds and max frame size, and enables the MAC. LMACs either connect to a PHY callback with `phy_connect_direct` and `phy_start`, use firmware autoneg polling, force a default 1G full-duplex link, or start a periodic link polling workqueue.

Link changes arrive through `bgx_lmac_handler` for PHY-backed links or `bgx_poll_for_link` for polled links. SGMII changes reprogram GMI speed/duplex/sample-point registers and restore RX/TX enable state; non-SGMII changes run `bgx_xaui_check_link`, which validates training, block lock or alignment, receive fault state, SMU idleness, and MAC faults. RGX links also call into XCV setup when RX/TX is enabled.

Filter controls maintain per-LMAC DMAC filter state so multiple VFs can share or remove multicast filters independently, then program CAM entries and RX DMAC mode for broadcast, all-multicast, or filtered multicast. Remove disables all LMACs, stops link work, disconnects PHYs, clears filters, frees dummy netdevices, frees the interrupt, and clears the global BGX lookup entry.

## Dependencies
- Internal headers `nic_reg.h`, `nic.h`, and `thunder_bgx.h`.
- Linux PCI, ACPI, OF/MDIO, PHY, netdevice, etherdevice, delayed workqueue, IRQ, and module APIs.
- Firmware or bootloader-provided LMAC mode, lane, training, and RX/TX LMAC count register values.
- `thunder_xcv.c` exported `xcv_init_hw` and `xcv_setup_link` for RGX/RGMII support.

## Integration Points
- NIC PF code uses the exported BGX APIs to discover BGX maps/LMAC counts, read link status, configure MAC addresses, enable/disable LMAC packet flow, set multicast modes, reset filters, configure timestamp insertion, manage pause flow control, set loopback, and read MAC stats.
- NIC VF code receives BGX information indirectly through PF mailbox messages and uses the stats/link structures defined in `thunder_bgx.h`.
- PHY drivers integrate through `phy_device`, `phy_connect_direct`, and `bgx_lmac_handler`.
- ACPI and Device Tree firmware descriptions provide MAC addresses and optional PHY handles.
- RGX operation depends on the singleton XCV driver being probed before `xcv_init_hw`/`xcv_setup_link` are useful.

## Risks
- Global `bgx_vnic` indexing combines node and BGX ID and relies on `max_bgx_per_node`; incorrect subsystem detection can misroute all exported operations.
- Link polling and PHY callbacks update LMAC state independently of PF/VF consumers, so stale link state can be exposed if polling is delayed or initialization fails.
- The DMAC filter list is shared by multiple VFs through a bitmap and is not visibly locked in this file; concurrent filter changes could race if callers do not serialize them.
- RGX paths call the XCV singleton without local probe ordering guarantees beyond `xcv_setup_link` checking for a missing `xcv` pointer.
- Hardware initialization relies heavily on firmware-provided mode/lane register values, especially on DLM/SLM platforms.
- Error paths around dummy netdevice allocation, PHY references, and IRQ registration must avoid leaks while probe can defer on missing PHY devices.

## Test/Build Signals
- Build signals include successful module compilation with ACPI and OF_MDIO enabled and disabled variants.
- Runtime signals include successful BGX/RGX PCI probe, correct QLM/DLM mode logging, successful PHY discovery or probe deferral, LMAC enable messages without reset/autoneg polling errors, stable link transitions, and no TX underflow interrupt storms.
- Functional validation should cover SGMII, QSGMII, RGMII/RGX, XFI/XLAUI/KR modes, PHY-backed and polled links, MAC filter programming from VF multicast changes, PFC get/set, timestamp enable/disable, loopback toggles, stats reads, and clean remove.
