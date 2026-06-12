# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-nuss.c

## Purpose
- Implements the TI K3 AM65 CPSW NUSS Ethernet platform driver and the per-port netdev operations.
- Owns platform probe/remove, runtime and system power transitions, external port discovery from device tree, MDIO child creation, phylink MAC callbacks, ALE initialization, devlink switch-mode control, switchdev notifier registration, DMA channel setup, descriptor rings, NAPI/IRQ handling, SKB/XDP TX and RX datapaths, VLAN filtering, multicast programming, and hardware timestamp configuration.

## Important APIs/Data Structures
- Registers `am65_cpsw_nuss_driver` with OF compatibles such as `ti,am654-cpsw-nuss`, `ti,am642-cpsw-nuss`, and CPSWxG variants.
- Uses `struct am65_cpsw_common`, `struct am65_cpsw_port`, `struct am65_cpsw_tx_chn`, `struct am65_cpsw_rx_chn`, and `struct am65_cpsw_rx_flow` from `am65-cpsw-nuss.h` as the shared driver state.
- Exposes `am65_cpsw_nuss_set_p0_ptype()`, `am65_cpsw_nuss_update_tx_rx_chns()`, and `am65_cpsw_port_dev_check()` to companion files.
- Netdev callbacks are collected in `am65_cpsw_nuss_netdev_ops`: open/stop/xmit, RX mode, stats, MAC address, TX timeout, VLAN add/delete, MII ioctl, traffic-control offloads, queue maxrate, BPF/XDP, and hwtstamp get/set.
- Phylink callbacks are `am65_cpsw_nuss_mac_config()`, `am65_cpsw_nuss_mac_link_down()`, and `am65_cpsw_nuss_mac_link_up()`.
- Devlink uses the runtime `switch_mode` parameter backed by `am65_cpsw_dl_switch_mode_get()` and `am65_cpsw_dl_switch_mode_set()`.

## Control Flow
- Probe copies SoC match data, maps `cpsw_nuss`, derives a switch ID from the resource start, counts `ethernet-ports`, enables runtime PM, initializes host and slave port metadata, optionally creates an MDIO child device, creates the ALE, initializes CPTS, creates phylink-backed netdevs, initializes DMA channels, registers devlink ports and netdevs, and registers bridge/switchdev notifiers.
- `ndo_open` resumes the device, resets the MAC slice, configures queue counts, starts common hardware on the first user, initializes per-port ALE state, connects phylink, restores VLANs, and starts link management.
- Common open programs CPSW host control registers, statistics enables, flow ID, checksum/remap settings, ALE defaults, host-port switch or EMAC mode, QoS P0 rates, RX queues, and TX queues. Common stop tears down TX/RX queues, disables ALE forwarding, stops ALE, and clears control/stat registers when the last port closes.
- TX maps the SKB linear area and fragments into CPPI5 host descriptors, records SKB/XDP ownership in descriptor software data, optionally prepares CPTS TX timestamps, accounts BQL, pushes through K3 UDMA glue, and stops queues when descriptor availability falls below `MAX_SKB_FRAGS`.
- RX NAPI pops a descriptor from a flow, decodes source port, unmaps the page, runs XDP if installed, builds an SKB for pass traffic, applies offload forwarding mark, attaches CPTS RX timestamp when enabled, sets checksum state from protocol-specific status words, submits GRO, allocates a replacement page, and requeues it to the RX flow.
- TX and RX IRQ handlers disable their IRQ and schedule NAPI. NAPI completion optionally uses hrtimer pacing before re-enabling IRQs. Teardown-completion descriptors signal `tdown_complete`.
- Suspend saves ALE and VLAN context, detaches/stops running netdevs, suspends CPTS, and removes DMA channels. Resume rebuilds DMA channels, restores CPTS, reopens running ports, restores VLAN registers, and restores ALE.

## Dependencies
- Includes Linux networking, phylink, PHY, platform, runtime PM, OF, regmap/syscon, DMA, page-pool, DSA, and switchdev APIs.
- Calls ALE helpers from `cpsw_ale.h`, MAC slice helpers from `cpsw_sl.h`, K3 UDMA glue and CPPI descriptor pool helpers, QoS hooks from `am65-cpsw-qos.h`, switchdev hooks from `am65-cpsw-switchdev.h`, and CPTS hooks from `am65-cpts.h`.
- Relies on device-tree nodes and properties including `ethernet-ports`, per-port `reg`, `label`, `phy-mode`, `ti,mac-only`, optional `ti,syscon-efuse`, `mdio`, and `cpts`.

## Integration Points
- `am65-cpsw-qos.c` is reached through `ndo_setup_tc`, `ndo_set_tx_maxrate`, link-up/down callbacks, and initial P0 rate programming.
- `am65-cpsw-switchdev.c` is registered for multi-port switch mode and depends on `am65_cpsw_port_dev_check()` to filter events to CPSW switch ports.
- `am65-cpts.c` provides PHC, RX/TX timestamp matching, and ESTF timers used by hwtstamp and taprio flows.
- The netdev bridge notifier in this file coordinates bridge upper linking with switchdev offload and drives `offload_fwd_mark` for RX SKBs.
- Devlink `switch_mode` switches between EMAC and switch ALE programming and updates per-port VLAN defaults.

## Risks
- The file has many staged resource lifetimes: PM runtime, phylink, devlink ports, netdevs, IRQs, DMA channels, page pools, and OF node references. Error-path ordering is critical.
- The remove path explicitly notes a resource leak if runtime resume fails during remove.
- TX and RX teardown depends on completion descriptors and hardware quirks; missed teardown completion logs timeouts and risks stale DMA state.
- Multi-port TX shares UDMA channels and uses per-channel spinlocks; incorrect queue/port attribution can break BQL accounting or wake the wrong queue.
- XDP setup restarts a running interface; failures during restart can leave the device down after a program change.
- Hardware timestamp setup only supports selected PTP filters and requires `CONFIG_TI_K3_AM65_CPTS`; callers must handle `-EOPNOTSUPP` and normalized filters.
- Switch-mode changes require RTNL locking and reject disabling switch mode while bridge members exist, but active ALE table clearing can affect traffic immediately.

## Test/Build Signals
- Build signals include successful compilation with `CONFIG_TI_K3_AM65_CPSW_NUSS`, optional `CONFIG_TI_K3_AM65_CPTS`, optional `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV`, and resolution of K3 UDMA, CPPI pool, ALE, MAC slice, QoS, switchdev, and CPTS symbols.
- Probe logs NUSS/CPSW versions, port count, quirks, and RX flow ID base.
- Runtime signals include netdev registration, phylink link-up/down, traffic through all configured TX queues and RX flows, XDP pass/drop/redirect/TX behavior, VLAN add/delete, multicast programming, bridge join/leave, devlink `switch_mode` toggling, hwtstamp get/set, and clean suspend/resume.
