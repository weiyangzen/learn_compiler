# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_ptp.c

## Purpose

`i40e_ptp.c` implements IEEE 1588/PTP hardware timestamp support for i40e devices. It registers and manages the PHC exposed through the kernel PTP clock framework, programs the hardware timestamping registers, services Tx and Rx hardware timestamps, handles timestamp hang recovery, preserves/restores PHC time across resets, and optionally controls external timestamp/PPS pins on a specific 25G SFP28 subdevice.

The hardware clock is a 64-bit nanosecond counter. The code writes link-speed-dependent increment values so the hardware time registers remain in nanoseconds at different link speeds.

## Important APIs/Data Structures

Exported driver-facing APIs include:

- `i40e_ptp_init()` / `i40e_ptp_stop()`: initialize or tear down PTP support, register/unregister the PHC, enable/disable hardware timestamp blocks, and restore/clear state.
- `i40e_ptp_set_increment()`: adjust clock increment rate after link changes.
- `i40e_ptp_hwtstamp_get()` / `i40e_ptp_hwtstamp_set()`: netdev timestamping configuration entry points.
- `i40e_ptp_tx_hwtstamp()` / `i40e_ptp_rx_hwtstamp()`: consume hardware timestamp registers and attach timestamps to SKBs.
- `i40e_ptp_tx_hang()` / `i40e_ptp_rx_hang()`: watchdog helpers for stale timestamp state.
- `i40e_ptp_save_hw_time()` / `i40e_ptp_restore_hw_time()`: reset-time preservation helpers.
- `i40e_ptp_alloc_pins()` / `i40e_ptp_free_pins()`: manage optional pin state memory.

Important internal data includes `struct i40e_pf` fields such as `ptp_caps`, `ptp_clock`, `ptp_tx`, `ptp_rx`, `ptp_tx_skb`, `ptp_tx_start`, `ptp_adj_mult`, `ptp_prev_hw_time`, `ptp_reset_start`, `tstamp_config`, `ptp_pins`, `ptp_rx_lock`, `tmreg_lock`, `latch_events`, and `latch_event_flags`.

The file defines PTP pin/LED state enums, a `struct i40e_ptp_pins_settings`, the static `sdp_desc[]` pin descriptors, and an allowed pin/LED state table used to validate board-specific pin combinations.

## Control Flow

Clock initialization begins in `i40e_ptp_init()`. It reads `I40E_PRTTSYN_CTL0_PF_ID_MASK` to ensure the current PF owns the port's 1588 logic. If the PF is eligible, it initializes locks, creates the PHC through `i40e_ptp_create_clock()`, enables `TSYNENA` in `I40E_PRTTSYN_CTL0` and `I40E_PRTTSYN_CTL1`, writes the link-speed-dependent increment, reapplies saved timestamp mode, restores PHC time, and programs the 1PPS signal.

PHC operations are registered through `struct ptp_clock_info`: `adjfine`, `adjtime`, `gettimex64`, and `settime64`. Small adjustments write `I40E_PRTTSYN_ADJ`; larger adjustments read the current PHC time, add a delta, write the full 64-bit time, and reprogram 1PPS. Reads latch low then high time registers, while writes program low then high because the hardware updates on the high write.

Timestamp mode configuration flows through `i40e_ptp_hwtstamp_set()` into `i40e_ptp_set_timestamp_mode()`. Tx mode toggles `pf->ptp_tx` and Tx timestamp interrupts. Rx filter selection sets `pf->ptp_rx` and programs `I40E_PRTTSYN_CTL1` message type, protocol version, and UDP-recognition fields. Unsupported filters return `-ERANGE`, and some specific requests are broadened to hardware-supported event filters.

Tx timestamp flow reads `I40E_PRTTSYN_TXTIME_L/H`, converts the 64-bit nanosecond value to `skb_shared_hwtstamps`, clears `__I40E_PTP_TX_IN_PROGRESS`, calls `skb_tstamp_tx()`, and frees the saved SKB. The Tx hang watchdog frees the SKB and clears the in-progress bit if the timestamp has not arrived within one second.

Rx timestamp flow tracks four hardware latch registers. `i40e_ptp_get_rx_events()` reads `I40E_PRTTSYN_STAT_1`, records first-observed jiffies for newly latched events, and updates `latch_event_flags`. `i40e_ptp_rx_hwtstamp()` verifies a descriptor-provided index is latched, clears the local latch bit, reads `I40E_PRTTSYN_RXTIME_L/H(index)`, and attaches the converted timestamp. The Rx hang watchdog clears latches older than one second and increments a cleared counter.

Pin and PPS control is optional. `i40e_is_ptp_pin_dev()` gates support to device `I40E_DEV_ID_25G_SFP28` with subdevice `0xB`. Pin operations validate whether the caller is on PF0, map PTP framework requests to internal pin states, validate against the allowed combinations table, program GPIO/LED registers, and reset timing events.

## Dependencies

This file includes `linux/ptp_classify.h`, `linux/posix-clock.h`, `i40e.h`, and `i40e_devids.h`. It depends on the Linux PTP clock framework, hwtstamp/netdev configuration structures, SKB timestamping helpers, workqueues, ktime/timespec helpers, spinlocks, mutexes, bit operations, jiffies timing, and device logging.

Hardware dependencies are the PRTTSYN, PFINT, GLGEN GPIO, and link-speed register macros. Firmware/Admin Queue dependency appears in `i40e_ptp_set_increment()`, which calls `i40e_aq_get_link_info()` before selecting the increment multiplier.

## Integration Points

The file integrates with the netdev timestamping ioctl/netlink path via `i40e_ptp_hwtstamp_get()` and `i40e_ptp_hwtstamp_set()`. It integrates with the transmit path through `pf->ptp_tx_skb` and `__I40E_PTP_TX_IN_PROGRESS`, and with the receive path through descriptor-provided timestamp register indices. It integrates with service/watchdog work through `i40e_ptp_tx_hang()` and `i40e_ptp_rx_hang()`.

It also integrates with reset handling by saving hardware time before reset and restoring an adjusted time afterward. Optional external pin support integrates with the kernel PTP pin configuration callbacks through `ptp_caps.verify` and `ptp_caps.enable`.

## Risks

- Only the PF selected by `PRTTSYN_CTL0.PF_ID` may control the clock. Calling PTP paths on a non-owner PF should remain disabled.
- `i40e_ptp_set_timestamp_mode()` cannot fully split Tx and Rx timestamp hardware behavior, so software flags must stay aligned with register programming.
- Rx latch handling depends on timely descriptor processing. Dropped timestamped packets can leave hardware latches occupied until watchdog cleanup.
- Tx timestamping allows one in-flight SKB. Failure to clear `__I40E_PTP_TX_IN_PROGRESS` blocks future timestamps.
- 100 Mbps link speed sets increment multiplier to zero and warns that 1588 is unsupported, effectively stopping the PHC.
- Pin configuration is board-specific and constrained by an explicit allowed-state table. Invalid enum values used as string indexes in warning paths would be risky, so callers must use the defined internal states.
- Time preservation across reset relies on monotonic elapsed time and the last saved PHC value. Long reset intervals or delayed save calls reduce accuracy.

## Test/Build Signals

Build signals include the presence of PTP framework members in `struct ptp_clock_info`, hwtstamp enums, i40e PF fields, register macros, and device ID constants. Compile coverage should catch signature drift in netdev hwtstamp entry points and PHC callbacks.

Runtime signals include successful `ptp_clock_register()`, visible PHC enable logs when debug is set, correct `ethtool`/hwtstamp configuration behavior, Tx timestamps delivered to SKBs, Rx timestamps attached when descriptor indices are latched, watchdog counters not growing unexpectedly, and no repeated warnings about unsupported PTP pin access or 100 Mbps operation. Hardware or emulation is needed for full behavioral validation because the core functionality depends on timestamp registers and interrupts.
