# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c

## Purpose

`stmmac_main.c` is the central Linux network driver implementation for Synopsys DesignWare/STMMAC Ethernet MAC instances. It binds the hardware-specific STMMAC abstraction layer to the kernel networking stack by implementing probe/remove, netdev operations, DMA descriptor allocation, RX/TX datapaths, interrupt and NAPI handling, phylink integration, PTP timestamping, VLAN filtering, XDP/AF_XDP support, traffic-control offloads, power management, and debug/devlink registration.

The file is intentionally broad: platform glue drivers provide resources and `plat_stmmacenet_data`, while this file owns the lifetime of `struct net_device`, `struct stmmac_priv`, DMA rings, NAPI instances, phylink, MDIO/PCS setup, and most runtime state transitions.

## Important APIs and Data Structures

- Exported helper APIs include `stmmac_set_clk_tx_rate()`, `stmmac_axi_blen_to_mask()`, `stmmac_get_phy_intf_sel()`, `stmmac_disable_rx_queue()`, `stmmac_enable_rx_queue()`, `stmmac_disable_tx_queue()`, `stmmac_enable_tx_queue()`, `stmmac_xdp_release()`, `stmmac_xdp_open()`, `stmmac_xsk_wakeup()`, `stmmac_reinit_queues()`, `stmmac_reinit_ringparam()`, `stmmac_plat_dat_alloc()`, `stmmac_dvr_probe()`, `stmmac_dvr_remove()`, `stmmac_suspend()`, `stmmac_resume()`, and `stmmac_simple_pm_ops`.
- `struct stmmac_priv` is the main driver state holder. This file populates and consumes fields such as `dev`, `device`, `ioaddr`, `plat`, `hw`, `dma_conf`, `channel`, `phylink`, `mii`, `xstats`, `rss`, `dma_cap`, `state`, `eee_ctrl_timer`, `service_task`, `af_xdp_zc_qps`, `wolopts`, and timestamping flags.
- `struct stmmac_dma_conf` groups ring sizing, DMA buffer size, and per-queue arrays for `struct stmmac_rx_queue` and `struct stmmac_tx_queue`.
- `struct stmmac_rx_queue` tracks RX descriptors, DMA addresses, page-pool or XSK buffers, XDP RXQ registration, refill cursors (`cur_rx`, `dirty_rx`), packet assembly state, and queue index.
- `struct stmmac_tx_queue` tracks TX descriptors, DMA mappings, pending SKBs/XDP frames, TSO/TBS state, completion cursors (`cur_tx`, `dirty_tx`), coalescing timer, XSK metadata, and queue index.
- `struct stmmac_channel` owns per-channel NAPI objects (`rx_napi`, `tx_napi`, and combined `rxtx_napi`) plus a spinlock used when enabling or disabling DMA IRQs.
- `stmmac_netdev_ops` wires the Linux netdev surface to local functions: open/stop, transmit, feature checks, MTU changes, RX mode, timeout reset, ioctl, statistics, TC setup, queue selection, MAC address changes, VLAN add/remove, BPF/XDP, XSK wakeup, and hardware timestamp get/set.
- `stmmac_phylink_mac_ops` supplies phylink callbacks for capability reporting, PCS selection, link up/down programming, EEE LPI control, and WoL control.
- Devlink support is minimal and exposes the `phc_coarse_adj` runtime boolean when timestamping is available.

## Control Flow

Probe starts through `stmmac_dvr_probe()`, which optionally calls platform initialization and then delegates to `__stmmac_dvr_probe()`. Probe validates DMA config, allocates a multi-queue `net_device`, initializes private stats/workqueue/timers, applies resets, initializes the HW abstraction (`stmmac_hw_init()`), configures netdev feature bits, registers NAPI, starts runtime PM, registers MDIO and PCS support, creates phylink, registers devlink and the netdev, and optionally creates debugfs entries.

Open starts through `stmmac_open()`. It builds a fresh DMA descriptor configuration with `stmmac_setup_dma_desc()`, resumes runtime PM, attaches the PHY through phylink, powers legacy SerDes if needed, then calls `__stmmac_open()`. The inner open copies the DMA config into `priv`, resets queue cursors, performs `stmmac_hw_setup()`, sets up PTP, initializes coalescing timers, starts phylink, restores VLAN state, requests IRQs, enables NAPI queues, starts netdev TX queues, and enables DMA IRQs.

Hardware setup centers on `stmmac_hw_setup()`. It blocks RX clock stop during reset-sensitive sections, initializes the DMA engine, writes the MAC address, initializes MAC core, MTL scheduling/routing/RSS, safety features, checksum offload, MAC RX/TX, DMA mode, MMC counters, RX watchdogs, ring lengths, TSO, split-header mode, VLAN insertion, TBS, real queue counts, DMA start, and hardware VLAN mode.

TX submission enters through `stmmac_xmit()` or, for accepted GSO packets, `stmmac_tso_xmit()`. Both paths validate descriptor availability, map skb data/fragments for DMA, populate descriptors, set checksum/VLAN/timestamp/TBS/interrupt-coalescing metadata, advance `cur_tx`, stop the netdev queue when low on descriptors, publish ownership to DMA with ordering barriers, update BQL, ring the DMA tail pointer, and arm the TX coalescing timer. `stmmac_tx_clean()` reclaims descriptors from NAPI, reads DMA status, handles timestamp completion, unmaps DMA buffers, returns SKBs/XDP frames/XSK completions, wakes stopped queues, updates stats, and may drive pending XSK TX.

RX polling uses `stmmac_rx()` for page-pool backed RX and `stmmac_rx_zc()` for AF_XDP zero-copy queues. The pollers walk descriptors until budget or DMA-owned descriptors stop progress, assemble multi-descriptor packets, handle discard/error state, apply XDP programs, build or extend SKBs, strip VLANs, attach RX timestamps and hashes, set checksum state, pass packets to GRO, update stats, and refill descriptors before returning. XDP actions may redirect, transmit back through `stmmac_xdp_xmit_xdpf()`, or consume/drop frames.

Interrupt flow depends on IRQ mode. Shared IRQs enter `stmmac_interrupt()`, which ignores events while down, checks safety errors, handles common MAC/PMT/LPI/EST/FPE/timestamp interrupts, then scans DMA channel status through `stmmac_dma_interrupt()`. Multi-MSI configurations split MAC, safety, per-TX, and per-RX handlers. `stmmac_napi_check()` disables the relevant DMA IRQ direction under the channel lock and schedules the appropriate NAPI object.

Close flows through `stmmac_release()` and `__stmmac_release()`. It optionally slows PHY for WoL, stops phylink, disables NAPI, cancels TX timers, disables netdev TX, frees IRQs, stops all DMA, frees descriptor resources, releases PTP, stops frame preemption validation, powers SerDes down, disconnects PHY, and drops the runtime PM reference.

Reset recovery uses `stmmac_global_err()` to mark `STMMAC_RESET_REQUESTED` and queue `service_task`. `stmmac_reset_subtask()` serializes through RTNL, marks the device down, closes and reopens the netdev, then clears reset state.

Suspend detaches a running netdev, disables queues and timers, stops DMA, powers down SerDes, either programs PMT WoL or disables MAC/pinctrl, suspends phylink, and calls platform suspend. Resume reverses platform and WoL state, optionally resets MDIO, powers SerDes, prepares phylink, clears descriptors, reruns hardware setup/timestamp/coalescing/RX mode/VLAN restore, enables queues and IRQs, resumes phylink, and reattaches the netdev.

## Dependencies

- Linux networking APIs: `net_device`, `net_device_ops`, NAPI, BQL, phylink, phylib ioctl, ethtool EEE/MMSV, VLAN helpers, GRO, XDP, AF_XDP, TC flower/u32/mqprio/CBS/TAPRIO/ETF hooks, devlink, and rtnetlink locking.
- DMA and memory APIs: coherent DMA allocation, streaming DMA map/unmap, page pool, `dma_rmb()`/`dma_wmb()`/`wmb()` ordering, `u64_stats_sync`, and per-CPU stats allocation.
- Runtime and system PM: `pm_runtime`, wake IRQs, pinctrl sleep/default states, reset controls, clock APIs, timers/hrtimers, workqueues, and PM suspend/resume callbacks.
- STMMAC internal headers and HAL callbacks: `stmmac.h`, `hwif.h`, `dwmac1000.h`, `dwxgmac2.h`, `stmmac_ptp.h`, `stmmac_fpe.h`, `stmmac_pcs.h`, and `stmmac_xdp.h`. Most register operations are dispatched through `stmmac_*` helper callbacks selected by `stmmac_hwif_init()`.
- Companion modules provide MDIO/PCS (`stmmac_mdio.c`), ethtool operations, PTP clock registration, XDP setup helpers, traffic-control offload implementations, safety feature helpers, FPE logic, RSS, and platform-specific resource population.

## Integration Points

- Platform glue drivers call `stmmac_plat_dat_alloc()` and `stmmac_dvr_probe()` with platform data and memory/IRQ resources; they later call `stmmac_dvr_remove()` and use exported PM ops.
- `stmmac_mdio_register()` and `stmmac_pcs_setup()` are called during probe before phylink setup; `stmmac_mdio_unregister()` and `stmmac_pcs_clean()` are called during teardown.
- Phylink drives `stmmac_mac_link_up()` and `stmmac_mac_link_down()` to program speed, duplex, pause, clocks, MAC enable, EEE link state, and timestamp latency correction.
- Netdev core calls `stmmac_netdev_ops`, including TX, feature negotiation, queue selection, stats, XDP, XSK wakeup, VLAN filtering, and timestamp configuration.
- IRQ handlers integrate with NAPI and DMA interrupt masking; NAPI pollers re-enable IRQ directions only after polling completes.
- XDP setup in other STMMAC files depends on exported `stmmac_xdp_release()`, `stmmac_xdp_open()`, and queue enable/disable helpers to rebuild rings when XDP or AF_XDP pool state changes.
- Devlink exposes timestamp coarse/fine update mode by calling into `stmmac_update_subsecond_increment()`.
- Debugfs, when enabled, exposes descriptor ring dumps and DMA capability dumps under the STMMAC debugfs root.

## Risks

- Descriptor ownership and ordering are critical. TX and RX paths rely on `dma_rmb()`, `dma_wmb()`, and `wmb()` around descriptor OWN bits and tail pointer updates; regressions can lead to DMA seeing partially initialized descriptors or the CPU reading stale status.
- Queue lifecycle has many interleavings: netdev open/close, MTU change, XDP pool changes, ring parameter changes, reset work, suspend/resume, and runtime PM all allocate, free, stop, and restart rings. Missing a timer cancel, IRQ disable, NAPI disable, or phylink clock block can cause use-after-free or register access while clocks are stopped.
- TX cleanup must match the descriptor bookkeeping used by normal SKB, jumbo, TSO, XDP_TX, XDP_NDO, and XSK_TX paths. The code intentionally stores DMA mappings only on selected descriptors for split buffers; changing this can unmap memory before DMA has finished.
- RX packet assembly handles multi-descriptor packets, split headers, FCS stripping, saved partial state, XDP tail adjustments, and zero-copy XSK constraints. Length miscalculation can cause skb corruption or page-pool misuse.
- Feature negotiation has hardware-specific exclusions: TSO is incompatible with TBS on a channel, hardware VLAN insertion is disabled for hardware TSO, checksum offload is disabled for unsupported queues or non-IP ethertypes, jumbo MTU is disallowed with XDP, and RX clock stop is blocked around register access.
- Error paths in probe/open/MTU-change must free only resources that were successfully initialized. Several allocation helpers can return after partial queue setup, so cleanup ordering matters.
- Multi-MSI and shared IRQ modes use different handler data pointers and free paths. Affinity hints and per-queue IRQ cleanup must remain aligned with requested IRQs.
- Runtime PM calls surround MDIO, MAC address updates, VLAN filter changes, open/close, and suspend/resume; missing `pm_runtime_put()` or accessing registers without resume can create power leaks or bus faults.

## Test and Build Signals

- Compile coverage should include configurations with and without `CONFIG_DEBUG_FS`, `CONFIG_PM`, `CONFIG_STMMAC_PLATFORM`, XDP/AF_XDP, PTP, phylink, and multi-MSI platform data because conditional code changes the visible operations and teardown paths.
- Probe smoke tests should verify successful `register_netdev()`, MDIO registration, PCS/phylink setup, devlink registration when timestamping is available, and clean failure unwinding for missing PHY, DMA allocation failure, IRQ request failure, and netdev registration failure.
- Runtime datapath tests should cover normal TX/RX, scatter-gather, checksum offload, TSO/USO, VLAN TX/RX/filtering, RSS, multi-queue operation, interrupt coalescing, TX timeout reset, and high load ring wraparound.
- XDP tests should cover XDP_PASS, DROP, ABORTED, TX, REDIRECT, `ndo_xdp_xmit`, AF_XDP zero-copy RX/TX, XSK wakeup, and transitions where pools are attached or detached while queues are running.
- PTP tests should cover timestamp enable/disable through `ndo_hwtstamp_set`, TX/RX timestamp delivery, suspend/resume timestamp reinitialization, and devlink `phc_coarse_adj` changes.
- Power-management tests should cover runtime PM open/close, WoL suspend/resume, non-WoL suspend/resume, MDIO reset on resume, SerDes power sequencing, and phylink resume ordering.
- Traffic-control tests should exercise flower/u32 offloads, mqprio, CBS, TAPRIO/EST, ETF/TBS, and FPE/MMSV link-state interactions.
- Debug/build warning signals include sparse or lockdep complaints around NAPI/RTNL/mutex/spinlock contexts, DMA API debugging for map/unmap balance, page-pool leak detection, and KASAN/KCSAN reports during reset, MTU change, and XDP pool switching.
