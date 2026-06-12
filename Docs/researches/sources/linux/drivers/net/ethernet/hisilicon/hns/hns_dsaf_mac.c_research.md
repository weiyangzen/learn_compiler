# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.c

## Purpose

This file implements the generic MAC orchestration layer for HNS DSAF ports. It parses MAC/PHY configuration from firmware, selects GMAC or XGMAC backends, manages MAC lifecycle, maps VF ids to DSAF inner ports, programs unicast/multicast/broadcast entries through DSAF, handles link and pause settings, and exposes stats, register dumps, LED, loopback, and promiscuous wrappers.

## Important APIs/Data Structures

- `hns_mac_init()` discovers port child nodes or falls back to legacy all-port initialization, allocates `struct hns_mac_cb` objects, parses configuration, and initializes backend drivers.
- `hns_mac_uninit()` resets LEDs, removes ACPI-created PHY devices, and clears MAC control-block slots.
- `struct hns_mac_cb` holds per-port firmware, register, PHY, media, LED, address-table, link, pause, and stats state.
- `struct mac_driver` is the backend operation table populated by GMAC or XGMAC configuration.
- Address APIs include `hns_mac_change_vf_addr()`, `hns_mac_add_uc_addr()`, `hns_mac_rm_uc_addr()`, `hns_mac_set_multi()`, `hns_mac_clr_multicast()`, and broadcast helpers.
- Link/control APIs include `hns_mac_get_link_status()`, `hns_mac_adjust_link()`, `hns_mac_set_mtu()`, `hns_mac_start()`, `hns_mac_stop()`, and pause/autoneg wrappers.

## Control Flow

- Port initialization discovers firmware child ports, validates `reg`, allocates MAC control blocks, then for each port resolves DSAF/MAC mode, media, PHY, CPLD/syscon, SFP, reset offsets, multicast mask, and register base address.
- `hns_mac_init_ex()` asks DSAF to fix the port work mode, builds `struct mac_params`, selects GMAC for sub-10G or XGMAC for 10G, resets the MAC, applies link settings, and enables broadcast for the MAC port.
- Link status reads the backend status and, for fiber, combines it with SFP presence and an anti-shake polling window when transitioning from down to up.
- VF address changes update DSAF unicast TCAM entries, remove stale entries when needed, optionally program the physical MAC address for VF 0, and update the software address slot.
- Multicast and broadcast helpers convert MAC/VF ids to DSAF table entries, using inner port numbers derived from queue mode and DSAF mode.
- Start and stop maintain a virtual-device reference count, toggle backend RX/TX only when appropriate, clear link state on stop, and reset the LED.

## Dependencies

- `hns_dsaf_main.h` for DSAF device state, table APIs, mode constants, and pause/promisc helpers.
- `hns_dsaf_misc.h` for misc operation selection, firmware platform-device lookup, reset, PHY-interface, SFP, CPLD, and LED hooks.
- `hnae.h` types via the listed headers for port/media/loopback enums.
- Kernel firmware APIs for OF and ACPI fwnodes, PHY lookup/registration, syscon/regmap, platform devices, and netdevice constants.
- Backend MAC configuration functions `hns_gmac_config()` and `hns_xgmac_config()` are selected by resolved MAC speed mode.

## Integration Points

- `hns_ae_adapt.c` calls this layer for all generic HNAE operations related to MAC addresses, multicast, MTU, link, pause, loopback, stats, LEDs, register dumps, FIFO drains, and promisc.
- `hns_dsaf_main.c` consumes MAC state when configuring port work rate and DSAF TCAM entries.
- `hns_dsaf_misc.c` provides the platform-specific misc operations used during MAC configuration, reset, SFP detection, serdes loopback, and LED changes.
- PHY integration supports OF-discovered PHYs and ACPI MDIO node references, with deferred probe when the MDIO bus is not ready.

## Risks

- Firmware parsing is central: missing or malformed `reg`, `phy-mode`, `serdes-syscon`, media type, reset offsets, or multicast mask can prevent initialization or change port behavior.
- `hns_mac_get_inner_port_num()` has DSAF-mode-specific validation; invalid mode/mac/vmid combinations fail address programming.
- The backend driver allocation uses devm memory, but `hns_mac_uninit()` clears pointers without calling backend `mac_free()` for every path, so reset side effects depend on earlier cleanup flows.
- Virtual-device reference counting in `hns_mac_start()` and `hns_mac_stop()` must stay balanced or the physical MAC can remain enabled or be disabled too early.
- Fiber link anti-shake adds delay and can suppress transient link-up indications.

## Test/Build Signals

- Build signal: both GMAC and XGMAC backend config functions must provide the callback set assumed by this file.
- Probe signal: `hns_mac_init()` should succeed with either child-port firmware nodes or legacy no-child-node layouts.
- Address signal: setting, adding, removing, and clearing UC/MC addresses should update DSAF TCAM state and software entry tracking consistently.
- Link signal: fiber ports should report down when SFP is absent even if backend link status reads up.
- Diagnostic signal: MAC stats/string counts and register dump counts are returned through backend callbacks and are aggregated by the AE adapter.
