# Research: sources/linux/drivers/net/ethernet/cadence/macb_ptp.c

## Purpose

`macb_ptp.c` implements IEEE 1588 Precision Time Protocol hardware timestamp support for Cadence GEM controllers. It registers a PHC, manages the GEM TSU timer, adjusts frequency/time, extracts RX/TX timestamps from extended DMA descriptors, and handles hwtstamp configuration from the networking stack.

## Important APIs/Data Structures

- `macb_ptp_desc()` locates the PTP timestamp descriptor extension after the base descriptor and optional 64-bit address extension.
- `gem_tsu_get_time()` and `gem_tsu_set_time()` implement `ptp_clock_info` time access for the GEM TSU registers.
- `gem_tsu_incr_set()`, `gem_ptp_adjfine()`, and `gem_ptp_adjtime()` program frequency and time adjustments.
- `gem_ptp_caps_template` provides the PHC operations: `adjfine`, `adjtime`, `gettimex64`, `settime64`, and `enable`.
- `gem_ptp_init()` registers the PTP clock, initializes base increment from `bp->tsu_rate`, and seeds the TSU from real time.
- `gem_ptp_remove()` unregisters the PTP clock and clears timer increment/adjust registers.
- `gem_ptp_rxstamp()` and `gem_ptp_txstamp()` attach hardware timestamps to received skbs or complete TX timestamp requests.
- `gem_get_hwtst()` and `gem_set_hwtst()` implement netdev hwtstamp get/set behavior through `struct macb_ptp_info`.

## Control Flow

PTP setup begins when `macb_main.c` detects GEM PTP capability and assigns `bp->ptp_info`. During netdev open, `gem_ptp_init()` copies the clock template, queries the TSU rate and max adjustment through the driver vtable, calculates the nominal increment, registers the PHC, initializes the TSU lock, and sets the hardware timer. TX and RX paths call the inline dispatch helpers in `macb.h`; those helpers call this file only when timestamping is enabled in `bp->tstamp_config`. Timestamp extraction validates the descriptor timestamp bit, reads `ts_1` and `ts_2`, expands the truncated descriptor seconds using the current TSU time, then writes the result to skb timestamp storage. Hwtstamp configuration maps Linux `HWTSTAMP_*` modes onto GEM TX/RX descriptor timestamp mode registers and one-step-sync control in `NCR`.

## Dependencies

This file depends on `CONFIG_MACB_USE_HWSTAMP`, the PTP clock subsystem, net timestamping APIs, `ptp_classify` constants, skb timestamp helpers, spinlocks, and the GEM register/bitfield definitions from `macb.h`. It also depends on GEM DMA PTP descriptor capability (`macb_dma_ptp(bp)`) and correct TSU clock rate reporting from `macb_main.c`.

## Integration Points

`macb_main.c` exposes `gem_ptp_info`, calls `ptp_init` on open, calls `ptp_remove` on close/suspend, reports timestamp capabilities through ethtool, and forwards netdev hwtstamp get/set operations. The TX completion path calls `gem_ptp_do_txstamp()` for timestamped packets that are not one-step sync frames. The GEM RX path calls `gem_ptp_do_rxstamp()` before handing packets to GRO. The descriptor layout must match `macb_dma_desc_get_size()` and ring allocation in the core driver.

## Risks

The TSU seconds value in DMA descriptors contains only low seconds bits, so `gem_hw_timestamp()` relies on current TSU time to reconstruct full seconds; rollover edge cases are handled but remain timing-sensitive. TSU register reads and writes are not fully atomic, so the code uses `tsu_clk_lock` and rollover checks. Hwtstamp requests are rejected when DMA PTP descriptors are unavailable. One-step sync modifies the global `NCR` OSS mode and must stay consistent with TX timestamp configuration. Incorrect TSU rate or missing `tsu_clk` causes inaccurate PHC increments.

## Test/Build Signals

Build coverage requires `CONFIG_MACB_USE_HWSTAMP=y`, where `macb_ptp.o` is linked into `macb.o`. Runtime signals include `gem-ptp-timer ptp clock registered`, a valid PHC index in `ethtool -T`, accepted `SIOCSHWTSTAMP`/netlink hwtstamp modes for supported filters, RX skb hardware timestamps when RX filtering is enabled, TX timestamps for `SKBTX_HW_TSTAMP`, and clean unregister/clear messages on close or remove.
