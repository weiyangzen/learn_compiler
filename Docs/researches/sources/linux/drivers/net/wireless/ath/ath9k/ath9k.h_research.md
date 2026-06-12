# Research: sources/linux/drivers/net/wireless/ath/ath9k/ath9k.h

## Purpose
`ath9k.h` is the private core header for the Linux ath9k driver. It declares shared driver state, internal data structures, feature-gated helper stubs, constants, and cross-file function prototypes used by PCI/AHB bus glue, TX/RX paths, beacon handling, channel context support, Bluetooth coexistence, LEDs, Wake-on-Wireless, antenna diversity, and the main device lifecycle.

## Important APIs/data structures
- Includes Linux kernel facilities for devices, interrupts, LEDs, completion, time, and hardware RNG, plus local ath9k headers `common.h`, `debug.h`, `mci.h`, and `dfs.h`.
- Externs include `ath9k_ops`, module parameters/control flags such as `ath9k_modparam_nohwcrypt`, `ath9k_led_blink`, `is_ath9k_unloaded`, `ath9k_use_chanctx`, and `ath9k_use_msi`.
- Descriptor and buffer structures include `ath_descdma`, `ath_txq`, `ath_frame_info`, `ath_rxbuf`, `ath_buf_state`, `ath_buf`, `ath_atx_tid`, `ath_tx`, `ath_rx_edma`, and `ath_rx`.
- Interface/channel structures include `ath_node`, `ath_tx_control`, `ath_acq`, `ath_chanctx`, `ath_chanctx_sched`, `ath_offchannel`, `ath_vif`, and `ath9k_vif_iter_data`.
- Feature structures include `ath_beacon`, `ath_btcoex`, `ath_ant_comb`, and the central `ath_softc`.
- Important helpers/macros include descriptor address conversion, aggregation/block-ack helpers, queue locking helpers, channel-context iteration, power-save flags, PCI quirk flags, LED pins, and TX/RX constants.
- Function prototypes define the internal contract for descriptor allocation, RX/TX setup and tasklets, aggregation, channel context, P2P/offchannel, VIF summary, beacons, ANI/calibration, resets, BT coexistence, LEDs, WoW, antenna combining, RNG, PCI/AHB init, and device init/deinit.

## Control flow
This header does not implement the driver lifecycle itself, but it wires together the control-flow boundaries. Bus code calls `ath9k_init_device()`/`ath9k_deinit_device()` and optional `ath_pci_init()`/`ath_ahb_init()`. Interrupts enter `ath_isr()` and tasklets/work items such as `ath9k_tasklet()`, `ath_tx_tasklet()`, `ath_rx_tasklet()`, `ath9k_beacon_tasklet()`, `ath_reset_work()`, ANI/calibration timers, and optional channel-context/offchannel workers. TX flows through `ath_tx_start()`, queue scheduling, aggregation start/stop, completion tasklets, and buffered-frame release. RX flows through `ath_startrecv()`, `ath_stoprecv()`, RX buffer rings, and RX tasklet processing.

## Dependencies
- Depends on mac80211/cfg80211 types such as `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_txq`, `cfg80211_chan_def`, and `cfg80211_wowlan`.
- Depends on local ath9k/ath common types such as `ath_softc`, `ath_common`, `ath_hw`, `ath9k_channel`, `ath9k_hw_cal_data`, `ath_bus_ops`, `ath9k_tx_queue_info`, `ath_rx_status`, `ath9k_ant_div_comb_lna_conf`, and debug/MCI/DFS support types from included headers.
- Conditional compilation depends on `CONFIG_ATH9K_CHANNEL_CONTEXT`, `CONFIG_ATH9K_BTCOEX_SUPPORT`, `CONFIG_MAC80211_LEDS`, `CONFIG_ATH9K_WOW`, `CONFIG_ATH9K_HWRNG`, `CONFIG_ATH9K_TX99`, `CONFIG_ATH9K_PCI`, and `CONFIG_ATH9K_AHB`.

## Integration points
- Serves as the shared ABI between ath9k implementation files: init, main, xmit, recv, beacon, channel-context, GPIO/LED, BT coexistence, debug, PCI, and AHB code all rely on the structures and prototypes here.
- `ath_softc` is the primary integration object tying hardware state, mac80211 state, DMA rings, power-save state, work items, beacons, optional features, and bus resources together.
- Feature-gated inline stubs let callers compile without scattering `#ifdef` logic across every call site.
- The PCI flags and bus init declarations connect the core driver to bus-specific device IDs and platform quirks.

## Risks
- This is a high-blast-radius header: changing structure layout, constants, or prototypes affects many driver translation units.
- Several helpers encode concurrency assumptions, especially queue spinlocks, tasklets, completions, timers, and work items; misuse can produce races or deadlocks.
- Conditional stubs must preserve semantics expected by callers when features are disabled. Returning a neutral value that callers misinterpret can create disabled-feature regressions.
- Aggregation, block-ack, and sequence macros depend on wraparound arithmetic; small changes can break reorder/retry behavior under load.

## Test/build signals
- Build signal: all ath9k objects compile under combinations of PCI/AHB, channel context, BT coexistence, LEDs, WoW, HWRNG, and TX99 options.
- Runtime signal: device probe/deinit, interrupt handling, TX/RX traffic, aggregation, beaconing, channel switching, power save, and reset recovery continue to work.
- Focused validation should include feature-disabled builds to exercise inline stubs, high-throughput aggregation traffic, multi-VIF/channel-context scenarios, suspend/resume, and error/reset paths.
