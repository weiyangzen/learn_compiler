# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth.c

## Purpose
`icssm_prueth.c` is the main Linux platform/netdevice driver for TI PRUSS ICSSM Ethernet. It probes PRU Ethernet instances from device tree, allocates PRUSS and OCMC/shared-memory resources, creates one or two Ethernet netdevices, boots the correct PRU firmware, runs the EMAC RX/TX data path, and switches between dual-EMAC and switch firmware when bridge offload conditions are met.

## Important APIs/Data Structures
- Exposes the platform driver `prueth_driver` for `ti,am57-prueth`, `ti,am4376-prueth`, and `ti,am3359-prueth`.
- Uses `struct prueth` as the shared device context and `struct prueth_emac` as each netdev private context from `icssm_prueth.h`.
- Defines EMAC queue geometry through `queue_infos` and exported `queue_descs`; switch-mode TX/RX uses `sw_queue_infos` from `icssm_prueth_switch.c`.
- Netdevice operations are `icssm_emac_ndo_open`, `icssm_emac_ndo_stop`, `icssm_emac_ndo_start_xmit`, `icssm_emac_ndo_get_stats64`, and `icssm_emac_ndo_set_rx_mode`.
- Exports helpers used by switchdev/switch code: `icssm_parse_packet_info`, `icssm_emac_rx_packet`, multicast filter bin helpers, and `icssm_emac_get_mc_hash`.
- Firmware selection is encoded in SoC-specific `struct prueth_private_data` tables with EMAC and SWITCH firmware filenames.

## Control Flow
Probe validates DT, finds `ethernet-ports`, obtains PRU remoteprocs, enables PRUSS MII_RT/XFR settings, maps PRUSS DRAM/shared RAM, allocates OCMC SRAM from a gen_pool, creates per-port netdevices, obtains the ICSS IEP, registers netdevices, and registers netdevice/switchdev notifiers. Open copies the current netdev MAC, initializes shared memory/MII settings once, configures either EMAC or switch port memory, initializes PTP/IEP once, boots PRU firmware, requests the RX IRQ, enables NAPI, starts PHY, enables the port, and marks the port configured. Stop reverses port enablement, PHY, NAPI, hrtimer, firmware, IRQ, switch memory, and IEP lifetime according to `emac_configured`.

TX maps VLAN PCP to a PRU priority queue, pads the skb, checks ring free space in PRU queue descriptors, copies packet bytes into OCMC, writes the first buffer descriptor into shared RAM or PRU DRAM, and advances the firmware-polled write pointer. RX IRQ only disables the IRQ and schedules NAPI. NAPI scans configured host queues, parses descriptors, bounds packet length, copies OCMC data into a new skb, learns switch FDB entries when needed, submits the skb to the stack, and advances/clears queue descriptors.

Bridge upper-device notifications update `br_members` and `hw_bridge_dev`; when both PRU ports join the same bridge the driver changes mode to switch firmware, and when no ports remain it changes back to dual EMAC. Mode changes stop running ports, update `eth_type`, then reopen the previously running ports.

## Dependencies
Depends on Linux networking, PHY, NAPI, bridge and switchdev notifier APIs, PRUSS remoteproc/pruss APIs, syscon/regmap MII_RT definitions from ICSSG headers, gen_pool SRAM allocation, and ICSS IEP time sync support. It depends heavily on firmware memory-map constants from `icssm_switch.h`, PTP offsets from `icssm_prueth_ptp.h`, and VLAN/multicast filter offsets from `icssm_vlan_mcast_filter_mmap.h`.

## Integration Points
The file is the hub for `icssm_prueth_switch.c` and `icssm_switchdev.c`: switch mode calls into switch host/port/FDB setup, and switchdev notifiers call back into multicast filter and FDB helpers. It integrates with device tree for PRU ports, IRQs, firmware match data, SRAM pools, PHYs, and MII_RT syscon. The Linux bridge integration uses `NETIF_F_HW_L2FW_DOFFLOAD`, `offload_fwd_mark`, and netdevice upper events. Firmware sees host state through shared RAM, DRAM, OCMC buffer descriptors, PRU constant tables C28/C30, and port control/status bytes.

## Risks
The driver and firmware must agree exactly on queue descriptors, memory offsets, buffer sizes, and ownership semantics; a mismatch can corrupt shared memory or lock queues. TX/RX copy paths manipulate firmware-owned ring pointers directly and rely on descriptor length validation to avoid stalls. Switch mode assumes both PRUs are present and both ports are configured for bridge offload. Mode changes stop and reopen netdevices, so failures can leave a subset of ports down. Multicast filter access uses per-emac `addr_lock` even though some state is shared. Error unwinding in probe/open has many resource phases and is sensitive to DT availability and deferred probe behavior.

## Test/Build Signals
Build coverage requires the TI PRUSS, remoteproc, PHY, switchdev, ICSS IEP, and MII_RT headers to be enabled. Useful runtime signals are successful platform probe, netdevice registration, firmware load/boot logs, RX IRQ/NAPI traffic, link adjustment messages, bridge attach/detach mode-change logs, and netdev stats for drops, RX length errors, and overflow errors. Hardware tests should cover single-port and dual-port EMAC, bridge-triggered switch mode, reopen after mode change, multicast filtering, VLAN PCP queue selection, suspend/resume, and firmware failure paths.
