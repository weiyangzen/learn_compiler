# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00dev.c

## Purpose
`rt2x00dev.c` implements generic rt2x00 device lifecycle, radio control, interrupt-context helpers, TX/RX completion processing, supported rate/channel registration, queue/firmware/debug/LED integration, probe/remove, and suspend/resume.

## Important APIs/Data Structures
Exported or central functions include `rt2x00lib_get_bssidx()`, `rt2x00lib_enable_radio()`, `rt2x00lib_disable_radio()`, `rt2x00lib_beacondone()`, `rt2x00lib_pretbtt()`, `rt2x00lib_dmastart()`, `rt2x00lib_dmadone()`, `rt2x00lib_txdone()`, `rt2x00lib_txdone_nomatch()`, `rt2x00lib_txdone_noinfo()`, `rt2x00lib_rxdone()`, `rt2x00lib_set_mac_address()`, `rt2x00lib_start()`, `rt2x00lib_stop()`, `rt2x00lib_probe_dev()`, `rt2x00lib_remove_dev()`, `rt2x00lib_suspend()`, and `rt2x00lib_resume()`. It defines `rt2x00_supported_rates[]` and throughput LED blink data.

## Control Flow
Probe initializes locks, workqueues, timers, driver data, hardware callbacks, queues, interface modes, mac80211 registration, link work, LEDs, debugfs, and rfkill polling. Start loads firmware, initializes queues/device, resets interface counters, and enables the radio. Radio enable initializes queues, enters hardware radio-on state, enables IRQs, turns LEDs on, starts queues, tuner, and watchdog. TX completion unmaps DMA, restores skb layout, updates debug/status/statistics, reports to mac80211, frees or returns skb, clears the queue entry, and wakes queues if below threshold. RX completion replaces the skb, parses hardware RX data through the driver callback, validates size, fixes crypto/L2 padding, computes rate index, handles powersave TIM and BAR matching, updates link/debug stats, fills mac80211 RX status, and submits the frame.

## Dependencies
The file depends on mac80211, OF MAC address helpers, workqueues, hrtimers, kfifo, queue APIs, firmware helpers, debugfs helpers, LEDs, rfkill polling, crypto helpers, and driver-provided `rt2x00lib_ops`.

## Integration Points
Bus drivers call `rt2x00lib_probe_dev()` and `rt2x00lib_remove_dev()`. mac80211 start/stop paths call `rt2x00lib_start()` and `rt2x00lib_stop()`. Low-level drivers call DMA/TX/RX helper functions from interrupt or completion contexts. Debugfs, LEDs, firmware, link tuning, and queue modules all converge here.

## Risks
Lifecycle ordering is delicate: work, tasklets, timers, queues, firmware, debugfs, and mac80211 registration must be unwound in the right order. TX status handling must preserve skb layout expected by mac80211. RX size validation prevents descriptor corruption from becoming memory misuse. BAR/BA matching uses RCU plus spinlocks and can race with TX completion. Suspend clears `DEVICE_STATE_PRESENT`, which many paths rely on for early exits.

## Test/Build Signals
Build the rt2x00 library and at least one bus driver. Runtime signals include successful `ieee80211_register_hw()`, interface creation, firmware loading, radio start/stop, TX status reporting, RX delivery, beacon handling, rfkill polling, debugfs and LED registration, clean remove, and suspend/resume without queued work or tasklet warnings.
