# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_prueth.c

## Purpose
`icssg_prueth.c` is the main non-SR1 platform driver for TI PRUSS ICSSG Ethernet. It probes device-tree resources, creates netdevs, manages PRU/RTU/TX_PRU firmware lifecycle, opens and stops DMA/NAPI queues, handles PHY link changes, exposes XDP/AF_XDP, coordinates bridge and HSR/PRP offload modes, and integrates timestamping and statistics work.

## Important APIs and Data Structures
The file defines the platform driver `icssg-prueth`, `emac_netdev_ops`, `prueth_iep_clockops`, platform data for AM654 and AM642, and exported `prueth_xsk_wakeup()` plus `prueth_dev_check()`.

Important local paths include `prueth_probe()`, `prueth_remove()`, `prueth_netdev_init()`, `emac_ndo_open()`, `emac_ndo_stop()`, `emac_adjust_link()`, `prueth_emac_common_start()`, `prueth_emac_common_stop()`, `prueth_emac_restart()`, bridge/HSR notifier helpers, multicast/FDB synchronization helpers, XDP and XSK setup helpers, and timestamp IRQ handling.

Driver state is carried in `struct prueth`, `struct prueth_emac`, `struct prueth_tx_chn`, `struct prueth_rx_chn`, firmware-name arrays, `struct emac_tx_ts_response`, and ICSSG shared-memory tables declared in headers.

## Control Flow
Probe parses `ethernet-ports`, validates available port nodes, maps MII_G_RT/MII_RT and optional PA stats regmaps, gets both PRU slices, reserves shared RAM and aligned SRAM/MSMC buffers, gets IEP instances, derives firmware names for EMAC/switch/HSR/PRP modes, initializes per-port netdevs, registers them, connects PHYs, and registers netdevice/switchdev notifiers when switch mode is supported.

Open initializes per-port DMA channels, TX NAPI, RX IRQ, and timestamp IRQ. The first open also clears shared memory, configures classifier defaults, initializes EMAC or offload mode shared state, configures each active slice, boots all PRU/RTU/TX_PRU firmwares, and initializes IEP time support. After firmware is running, it updates RX flow ID, programs MTU, creates RX/TX queues, starts PHY, increments `emacs_initialized`, and schedules stats work. Stop reverses this: stops TX and PHY, unsyncs multicast state, tears down TX/RX queues, cancels work, stops shared firmware when the last port closes, frees IRQs, removes NAPI, cleans DMA channels, and decrements the shared open count.

Link adjustment reacts to PHY changes by updating speed/duplex/link state, programming half-duplex seed, RGMII config, IPG, firmware speed, and port forward/disable state. Bridge notifier paths offload both ICSSG ports to one bridge, switch firmware mode when both ports join, and restart firmware when mode changes. HSR/PRP notifier paths require both ports on one HSR/PRP master, select HSR or PRP firmware names, update host MAC, and restart into or out of HSR offload mode. Multicast work programs FDB/VLAN membership and handles overlapping HSR master/slave memberships.

XDP setup installs or removes a BPF program, XDP NDO transmit maps frames to a CPU-selected TX queue, and AF_XDP pool enable/disable temporarily disables the firmware port, rebuilds RX queues around the XSK pool memory model, and wakes RX/TX NAPI as needed.

## Dependencies
This file depends on Linux netdev, PHY, switchdev, HSR, VLAN, XDP/AF_XDP, PTP timestamping, DMA/K3 UDMA glue, CPPI descriptor pools, page pools, PRUSS remoteproc, PRUSS memory regions, syscon regmaps, SRAM genpools, and helpers implemented in `icssg_config.c`, `icssg_mii_cfg.c`, common ICSSG code, classifier code, stats code, and switchdev code.

## Integration Points
It is the owner of runtime `struct prueth` and `struct prueth_emac` instances consumed by all listed support files. It assigns `icssg_ethtool_ops`, calls `icssg_config()` and FDB/VLAN APIs, registers switchdev notifiers, uses common DMA/NAPI helpers declared in `icssg_prueth.h`, and exposes `prueth_dev_check()` for switchdev filtering. It also provides the bridge/HSR mode transitions that determine which firmware names `prueth_emac_start()` boots.

## Risks
Shared firmware lifecycle is coupled to `emacs_initialized`; failures during partial open/stop can leave firmware or IEP state mismatched with netdev state. Mode transitions restart both ports and assume both `emac[0]` and `emac[1]` exist and are usable. The bridge path returns `NOTIFY_DONE` from a function typed as `int` error in one success path, which works only because notifier errno conversion treats zero-like values carefully. AF_XDP enable paths can return after DMA mapping without unmapping if port-disable or queue recreation fails. HSR multicast membership logic is complex and depends on Linux address refcount and `synced` semantics. Device-tree firmware name replacement assumes the EMAC firmware names contain `"eth"`; otherwise mode-specific firmware falls back to the original name.

## Test and Build Signals
Build signals include module compilation for `ti,am654-icssg-prueth` and `ti,am642-icssg-prueth`, plus link resolution against common ICSSG helpers. Runtime tests should cover single and dual-port EMAC bring-up, port down/up ordering, bridge join/leave with VLANs and MDB/FDB entries, HSR and PRP offload join/leave, 10/100/1000 link changes, TX/RX timestamping, ethtool stats, XDP generic/offload paths supported here, AF_XDP pool attach/detach, and driver remove after ports were running.
