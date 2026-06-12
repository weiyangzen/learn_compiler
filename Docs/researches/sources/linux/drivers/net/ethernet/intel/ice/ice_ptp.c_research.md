# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ptp.c

## Purpose

`ice_ptp.c` is the Intel ICE driver's main Precision Time Protocol implementation. It connects the NIC hardware clock to the Linux `PTP_1588_CLOCK` framework, manages hardware timestamp configuration for netdev users, extends compact hardware timestamps into nanosecond values, services Tx/Rx timestamp paths, configures PTP GPIO features, and coordinates PTP reset/rebuild behavior across adapter ports.

The file is device-family aware. E810, E830, E82x generic MAC, and E825C-style ETH56G paths share the same high-level PTP API but differ in PHY timestamp register layout, interrupt ownership, cross timestamp support, pin descriptions, and PHY calibration requirements.

## Important APIs and Data Structures

Key exported entry points are `ice_ptp_init`, `ice_ptp_release`, `ice_ptp_prepare_for_reset`, `ice_ptp_rebuild`, `ice_ptp_queue_work`, `ice_ptp_link_change`, `ice_ptp_hwtstamp_get`, `ice_ptp_hwtstamp_set`, `ice_ptp_request_ts`, `ice_ptp_process_ts`, `ice_ptp_ts_irq`, `ice_ptp_tx_tstamps_pending`, `ice_ptp_read_src_clk_reg`, `ice_ptp_get_rx_hwts`, `ice_ptp_restore_timestamp_mode`, `ice_ptp_extts_event`, `ice_ptp_req_tx_single_tstamp`, and `ice_ptp_complete_tx_single_tstamp`.

The Linux PTP callback surface is built in `ice_ptp_set_caps`. It fills `struct ptp_clock_info` with `adjtime`, `adjfine`, `gettimex64`, `settime64`, optional `getcrosststamp`, GPIO `enable`, GPIO `verify`, periodic output count, external timestamp count, pin configuration, and supported feature flags.

The main state container is `pf->ptp`, a `struct ice_ptp` declared in `ice_ptp.h`. This C file uses it to hold the current state, timestamp configuration, Tx interrupt mode, per-port tracker, cached PHC time, kthread worker, pin descriptors, cached PEROUT and EXTTS requests, registered `ptp_clock`, reset time, and timestamp counters.

Tx timestamp tracking is centered on `struct ice_ptp_tx`. `ice_ptp_alloc_tx_tracker` allocates per-index `struct ice_tx_tstamp` records plus `in_use` and `stale` bitmaps. `block`, `offset`, `len`, and `has_ready_bitmap` describe the hardware timestamp register partition for the current port and device family.

The file defines static pin descriptor tables for E82x, E825C, E810, and DPLL-enabled pin naming. `ice_ptp_set_funcs_e810` can also populate descriptors from NVM SDP connection data by calling `ice_ptp_read_sdp_ac` and `ice_ptp_parse_sdp_entries`.

Cross timestamp support uses `struct ice_crosststamp_cfg` and `struct ice_crosststamp_ctx` to abstract the lock, control, ART time, and device time registers for E82x-like devices and, when `CONFIG_ICE_HWTS` is enabled, E830.

## Control Flow

Initialization starts in `ice_ptp_init`. It marks PTP as initializing, records the hardware lane as the port number, initializes PTP hardware metadata, selects Tx interrupt mode, and, if this PF owns the source timer and is primary, sets the adapter control PF and initializes the owner clock. Owner initialization calls `ice_ptp_init_phc`, `ice_tspll_init`, takes the global PTP lock, programs the base increment value and initial time, configures PHY timestamp interrupts, and registers the Linux PTP clock. All PFs then register their port on the adapter port list, initialize the per-port Tx tracker, restart PHY timestamping, configure Tx interrupt delivery, enter `ICE_PTP_READY`, and start a kthread worker for periodic cache updates.

Normal clock operations flow through PTP callbacks. `ice_ptp_gettimex64` reads the source clock via `ice_ptp_read_src_clk_reg`. `ice_ptp_adjfine` adjusts the increment value derived from `ice_base_incval`. `ice_ptp_settime64` and `ice_ptp_adjtime` disable periodic outputs, update the PHC, refresh cached PHC time, mark outstanding Tx timestamps stale, then restore outputs. Large time adjustments use a get-adjust-set path through `ice_ptp_adjtime_nonatomic`.

Rx timestamp configuration flows through `ice_ptp_hwtstamp_set`. The accepted Tx modes are off and on. Many PTP/NTP Rx filters collapse to `HWTSTAMP_FILTER_ALL`; unsupported filters return `-ERANGE`. Applying the configuration calls `ice_ptp_restore_timestamp_mode`, which updates Tx interrupt enablement, marks Rx rings timestamp-enabled when appropriate, and triggers a software Tx timestamp interrupt.

Rx timestamp consumption is simple: `ice_ptp_get_rx_hwts` verifies the descriptor valid bit, reads the ring's cached PHC time, extracts the 32-bit timestamp high field, and extends it with `ice_ptp_extend_32b_ts`.

Tx timestamp requests start in `ice_ptp_request_ts`. Under the tracker spinlock, it verifies the tracker is initialized and not calibrating, finds a free timestamp index, stores an SKB reference and start time, marks the SKB as `SKBTX_IN_PROGRESS`, and returns the PHY-visible index including any per-port offset. Completion is device-dependent. E810 low-latency interrupt mode uses `ice_ptp_req_tx_single_tstamp` and `ice_ptp_complete_tx_single_tstamp` through firmware proxy registers. Other paths use `ice_ptp_process_tx_tstamp`, which checks ready bits when available, reads PHY timestamp memory, detects stale cached values on devices without ready bitmaps, drops expired or invalid requests, extends the 40-bit hardware timestamp, reports it with `skb_tstamp_tx`, and frees the SKB.

Interrupt handling enters `ice_ptp_ts_irq`. E810 low-latency devices request one pending timestamp in the top half. E82x and E825C queue threaded bottom-half work if the PF handles Tx interrupts. E830 processes timestamps directly in the top half and retriggers the software interrupt while work remains. `ice_ptp_process_ts` dispatches according to `ICE_PTP_TX_INTERRUPT_NONE`, `SELF`, or `ALL`; owner mode can iterate the adapter port list and process timestamps for every port.

The periodic worker `ice_ptp_periodic_work` runs while PTP is ready. It refreshes cached PHC time, checks whether PHY timestamp ready state needs a software interrupt nudge, and reschedules itself after 500 ms or quickly after cache update contention.

Link changes update the per-port link state and may restart or stop PHY timestamping. Generic E82x paths require Vernier calibration through `ice_ptp_port_phy_restart`, `ice_start_phy_timer_e82x`, and delayed `ice_ptp_wait_for_offsets`. E825C paths call ETH56G timer helpers and may also update SyncE/DPLL hardware when DPLL support is enabled.

GPIO ancillary features are handled through `ice_ptp_gpio_enable`. PEROUT requests flow through `ice_ptp_cfg_perout`, which calculates period, phase/start time, delay compensation, and writes GLTSYN target/clock output/GPIO registers. EXTTS requests flow through `ice_ptp_cfg_extts`, which configures input edge detection, GPIO muxing, and interrupt enablement. `ice_ptp_extts_event` reads captured event registers, applies input delay compensation, and reports `PTP_CLOCK_EXTTS` events.

Reset preparation moves ready PTP into resetting, disables timestamping, cancels periodic work, releases trackers for non-PFR resets, disables outputs, disables the source clock, and records wall-clock time. Rebuild reinitializes owner hardware, restores time using cached PHC plus elapsed real time when available, flushes timestamp trackers, reenables PHY interrupts, restarts PHYs, restores PEROUT/EXTTS, and marks PTP ready.

Release disables timestamp modes, removes the port from the adapter list, releases Tx tracking, disables EXTTS and PEROUT, cancels work, stops PHY timestamping, destroys the worker, unregisters the PTP clock, and clears state.

## Dependencies

This file includes `ice.h`, `ice_lib.h`, and `ice_trace.h`. Through those headers and `ice_ptp.h`, it depends on ICE PF, adapter, hardware, VSI, ring, interrupt, DPLL, trace, reset, and feature-flag structures.

It depends heavily on the lower PTP hardware layer from `ice_ptp_hw.h` and related definitions. Examples include `ice_ptp_init_hw`, `ice_ptp_init_phc`, `ice_tspll_init`, `ice_ptp_lock`, `ice_ptp_unlock`, `ice_ptp_write_incval`, `ice_ptp_write_incval_locked`, `ice_ptp_init_time`, `ice_ptp_adj_clock`, `ice_get_base_incval`, `ice_get_ptp_src_clock_index`, `ice_get_phy_tx_tstamp_ready`, `ice_read_phy_tstamp`, `ice_clear_phy_tstamp`, `ice_check_phy_tx_tstamp_ready`, `ice_ptp_reset_ts_memory`, `ice_phy_cfg_intr_e82x`, `ice_phy_cfg_intr_eth56g`, `ice_start_phy_timer_e82x`, `ice_stop_phy_timer_e82x`, `ice_start_phy_timer_eth56g`, and `ice_stop_phy_timer_eth56g`.

It uses Linux kernel PTP APIs such as `ptp_clock_register`, `ptp_clock_unregister`, `ptp_clock_index`, `ptp_clock_event`, `ptp_read_system_prets`, `ptp_read_system_postts`, and `get_device_system_crosststamp`.

It uses kernel concurrency primitives including spinlocks, mutexes, kthread delayed work, IRQ synchronization, bitmaps, jiffies timeout helpers, and register polling helpers. It uses net stack timestamp structures and SKB helpers including `struct kernel_hwtstamp_config`, `struct skb_shared_hwtstamps`, `skb_tstamp_tx`, `skb_get`, and `dev_kfree_skb_any`.

## Integration Points

The netdev timestamp ioctl or netlink path integrates through `ice_ptp_hwtstamp_get` and `ice_ptp_hwtstamp_set`. Tx packet paths integrate through `ice_ptp_request_ts` to allocate a timestamp slot and through later IRQ/thread processing to complete SKBs. Rx packet paths integrate through `ice_ptp_get_rx_hwts`, using ring-specific cached PHC time updated by the periodic worker.

The Linux PTP character device integrates via the `ptp_clock_info` callbacks registered in `ice_ptp_create_clock`. Userspace tools such as `phc2sys`, `ptp4l`, and pin control consumers reach the driver through these callbacks.

Adapter-wide ownership is represented by `adapter->ctrl_pf` and `adapter->ports`. Generic E82x/E825C hardware can have the source timer owner process timestamps for all ports, so the C file coordinates multiple PFs through the shared adapter port list.

Interrupt integration uses `PFINT_OICR_ENA`, `PFINT_TSYN_MSK`, `PFINT_OICR`, device-specific PHY timestamp interrupt configuration, and the driver's miscellaneous thread bit `ICE_MISC_THREAD_TX_TSTAMP`.

Reset and rebuild integration is explicit: the driver must call `ice_ptp_prepare_for_reset` before disruptive resets and `ice_ptp_rebuild` after hardware is usable. Timestamp mode restoration is separated into `ice_ptp_restore_timestamp_mode` so VSI rebuild can restore ring-level Rx timestamping at the right time.

## Risks

Timestamp extension correctness depends on keeping cached PHC time fresh. The algorithm assumes captured 32-bit timestamps are within roughly 2.1 seconds of the cached value. The code mitigates this with periodic 500 ms updates and two-second Tx request timeouts, but scheduler delays or `ICE_CFG_BUSY` contention can still lead to discarded or wrong timestamps.

Concurrency is delicate. Tx tracker state is protected by spinlocks, but PHY reads may sleep and therefore happen outside the lock. Correctness relies on `in_use` bit ownership rules, stale bit marking after clock changes, and release paths using `synchronize_irq` before freeing tracker memory.

Hardware-family branching creates risk when adding a new MAC type. E810 lacks a ready bitmap and may use firmware low-latency proxy registers; E82x shares timestamp blocks by quad and requires offset calibration; E830 can process timestamps in the IRQ top half; E825C uses ETH56G and DPLL-specific helpers. Missing one branch can silently disable or misconfigure timestamping.

PEROUT and EXTTS state is cached in software and replayed after reset. Failures during disable, clock adjustment, or re-enable can leave hardware and cached request state diverged. PEROUT start-time math also depends on propagation delay and half-period constraints.

The reset path has special handling for PFR versus broader resets and a TODO in secondary NAC rebuild handling. Multi-PF reset sequencing is a likely source of integration bugs.

Pin configuration can come from static tables or NVM. Invalid, missing, or corrupted SDP data falls back to defaults or disables pin support; mismatches between pin descriptor indexes, GPIO mux values, and PTP channels could expose incorrect pin behavior to userspace.

## Test and Build Signals

Compile coverage requires `CONFIG_PTP_1588_CLOCK`; cross timestamp variants also depend on `CONFIG_ICE_HWTS`, PCIe PTM, ART support, and x86 feature checks. The companion header provides stubs when PTP clock support is disabled, so both enabled and disabled configurations should build.

Important build signals are unresolved symbol or type errors around ICE hardware helpers, register macros, `guard` and `scoped_guard` helpers, PTP kernel APIs, and DPLL/SyncE helper calls.

Runtime validation should cover PTP clock registration, `ethtool -T` capability exposure, hardware timestamp get/set calls, Tx timestamp completion under traffic, Rx timestamp extraction, PHC read/set/adjust operations, PEROUT and EXTTS pin requests, link-down timestamp dropping, reset/rebuild restoration, and device-family-specific paths.

Useful negative tests include unsupported hwtstamp filters, unsupported pin functions, busy PTP hardware semaphore, stale cached PHC time, expired Tx timestamp slots, no ready bitmap behavior, link-down drops, failed PHY timestamp ready reads, and reset during outstanding timestamp requests.
