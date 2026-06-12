# Research: sources/linux/drivers/net/ethernet/intel/igb/igb_ptp.c

## Purpose
This file implements Precision Time Protocol and hardware timestamp support for the `igb` physical-function driver. It supports older 82576/82580-style timecounters, I350/I354 variants, and I210/I211 hardware clocks with direct seconds/nanoseconds registers. It exposes PHC operations, Tx/Rx hardware timestamp configuration, external timestamp and periodic-output SDP pin handling, overflow maintenance, and reset/suspend/stop recovery.

## Important APIs/Data Structures
The primary exported driver entry points are `igb_ptp_init`, `igb_ptp_reset`, `igb_ptp_suspend`, `igb_ptp_stop`, `igb_ptp_hwtstamp_get`, `igb_ptp_hwtstamp_set`, `igb_ptp_rx_pktstamp`, `igb_ptp_rx_rgtstamp`, `igb_ptp_rx_hang`, and `igb_ptp_tx_hang`. Internally, `struct ptp_clock_info` is filled differently per MAC type, `adapter->cc` and `adapter->tc` provide cyclecounter/timecounter conversion for 82576/82580-family devices, and I210/I211 use `igb_ptp_read_i210`/`igb_ptp_write_i210`.

The file depends heavily on adapter state in `struct igb_adapter`: `ptp_clock`, `ptp_caps`, `ptp_flags`, `tmreg_lock`, `ptp_tx_work`, `ptp_overflow_work`, `ptp_tx_skb`, `tstamp_config`, SDP pin descriptors, per-output schedules, timeout counters, and link speed latency constants. Register access is through `rd32`, `wr32`, and `wrfl` macros from the `igb` hardware layer.

## Control Flow
Initialization switches on `hw->mac.type`. 82576 uses a shifted cyclecounter and overflow work; 82580/I350/I354 use a 40-bit cyclecounter, SDP pins, external timestamps, and periodic outputs; I210/I211 use direct seconds/nanoseconds time registers and PPS support. Successful registration initializes locks/work items, stores default timestamp config, and calls `igb_ptp_reset`.

Time adjustment flows through `ptp_clock_info` callbacks. `adjfine` rewrites `TIMINCA` differently for 82576 and 82580-style hardware. `adjtime` either adjusts the software timecounter or reads/adds/writes I210 time registers. `gettimex64` samples hardware registers while also bracketing with system timestamp capture. `settime64` reinitializes the timecounter or writes I210 registers.

Timestamp configuration enters through `igb_ptp_hwtstamp_set`, validates the requested Tx type and Rx filter, programs `TSYNCTXCTL`, `TSYNCRXCTL`, `TSYNCRXCFG`, Ethernet type filters, and UDP flow filters, and clears stale timestamp registers. Tx timestamp completion is asynchronous: `igb_ptp_tx_work` polls validity, calls `igb_ptp_tx_hwtstamp`, converts the register timestamp, applies link-speed latency adjustment on I210/I211, unlocks the single outstanding Tx timestamp slot, notifies the stack, and frees the skb. Rx packet timestamps are either inline packet headers (`igb_ptp_rx_pktstamp`) or shared hardware registers (`igb_ptp_rx_rgtstamp`).

## Dependencies
This file depends on Linux PTP, timestamping, skb, workqueue, timer, and timecounter APIs, plus `ptp_find_pin`, `ptp_clock_register`, `skb_tstamp_tx`, `kernel_hwtstamp_config`, and PTP filter constants. Hardware constants and adapter definitions come from `igb.h`, including MAC type enums, PTP flags, register offsets, TSYNC interrupt masks, SDP counts, and I210 latency constants.

## Integration Points
The netdev timestamp ioctl path calls `igb_ptp_hwtstamp_get` and `igb_ptp_hwtstamp_set`. Rx clean paths call `igb_ptp_rx_pktstamp` or `igb_ptp_rx_rgtstamp`, and Tx completion/interrupt/watchdog paths call the Tx timestamp work and hang recovery helpers. Device probe/reset/suspend/remove paths call `igb_ptp_init`, `igb_ptp_reset`, `igb_ptp_suspend`, and `igb_ptp_stop`. PTP pin requests from the PHC subsystem flow through the `enable` and `verify` callbacks installed in `ptp_caps`.

## Risks
The timer register lock is critical because several hardware clocks latch multi-register values; missing it can produce torn timestamps. 82580 timecounter overflow is short enough that delayed overflow work must run reliably. Tx timestamping allows one outstanding skb; stale `ptp_tx_skb` or missed valid bits can block future timestamps until hang recovery clears hardware. Hardware-specific differences are sharp: 82575 cannot enable timestamping, 82576 has limited Rx timestamp filtering, and I210/I211 require direct register time writes plus latency adjustments. SDP pin muxing can conflict between EXTS and PEROUT users, so `ptp_find_pin` and `verify` are part of the safety model.

## Test/Build Signals
Build coverage requires `CONFIG_IGB` plus kernel PTP timestamping APIs and the register definitions in `igb.h`. Useful runtime signals include PHC registration logs, `ethtool -T`/hardware timestamp configuration success, `phc2sys` or `testptp` clock adjustments, Tx/Rx timestamp delivery, SDP EXTS/PEROUT behavior, and watchdog counters such as `tx_hwtstamp_timeouts`, `rx_hwtstamp_cleared`, and `tx_hwtstamp_skipped` where exposed by the driver.
