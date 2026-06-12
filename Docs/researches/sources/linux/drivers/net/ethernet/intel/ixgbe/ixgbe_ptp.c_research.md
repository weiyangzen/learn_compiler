# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_ptp.c

## Purpose
`ixgbe_ptp.c` implements Precision Time Protocol support for ixgbe hardware. It registers and manages the PHC, configures hardware timestamp filters, converts device timestamp registers into kernel timestamps, manages cyclecounter/timecounter state across MAC generations, supports PPS output on SDP pins, and detects or clears RX/TX timestamp hangs.

## Important APIs and Data Structures
- PHC operations are wired through `adapter->ptp_caps`: `adjfine`, `adjtime`, `gettimex64`, `settime64`, and `enable`.
- Cyclecounter readers `ixgbe_ptp_read_82599` and `ixgbe_ptp_read_X550` convert hardware SYSTIME layouts into cycle values.
- `ixgbe_ptp_convert_to_hwtstamp` maps raw TX/RX timestamp register values through `adapter->hw_tc` into `skb_shared_hwtstamps`.
- Timestamp configuration APIs are `ixgbe_ptp_hwtstamp_get`, `ixgbe_ptp_hwtstamp_set`, and `ixgbe_ptp_set_timestamp_mode`.
- Runtime maintenance APIs include `ixgbe_ptp_overflow_check`, `ixgbe_ptp_rx_hang`, `ixgbe_ptp_tx_hang`, `ixgbe_ptp_rx_pktstamp`, `ixgbe_ptp_rx_rgtstamp`, and TX timestamp work.
- Lifecycle APIs include `ixgbe_ptp_init`, `ixgbe_ptp_reset`, `ixgbe_ptp_suspend`, and `ixgbe_ptp_stop`.
- Constants define incval values, shift values, overflow periods, TX timeout, base periods for X550/e610, and TIMINCA masks.

## Control Flow
Initialization creates a PHC for supported MACs, initializes TX timestamp work, resets timestamp hardware, starts the cyclecounter, initializes SYSTIME, and seeds the timecounter from real time. MAC generation determines the clock math: 82599/X540 use fixed-point SYSTIME with link-speed-dependent `TIMINCA`, while X550/X550EM/x550em_a/e610 use seconds/nanoseconds-style registers with possible clock-frequency correction. Link speed changes call `ixgbe_ptp_start_cyclecounter` to update cyclecounter parameters without directly reinitializing the timecounter.

User timestamp configuration validates TX type and RX filter, broadens unsupported precise requests to hardware-supported modes where needed, writes `TSYNCTXCTL`, `TSYNCRXCTL`, `RXMTRL`, and ETQF filter registers, updates adapter flags, and clears stale timestamp latches. TX timestamping stores one in-flight skb, polls the valid bit via workqueue, converts the timestamp, notifies the stack, and clears state. RX timestamping either extracts a trailer timestamp from packet data or reads latched RX timestamp registers. Watchdog helpers keep short hardware counters from overflowing unnoticed and clear latched timestamps after timeout.

## Dependencies
The file depends on `ixgbe.h`, Linux PTP clock APIs, PTP packet classification constants, clocksource/timecounter helpers, workqueues, spinlocks, skb timestamp APIs, and ixgbe register macros. It relies heavily on adapter fields such as `hw_cc`, `hw_tc`, `tmreg_lock`, `ptp_clock`, `ptp_tx_skb`, `flags`, `flags2`, link speed, and timestamp configuration.

## Integration Points
Netdev hwtstamp operations call the get/set APIs. Tx/Rx datapaths call the packet/register timestamp helpers. Interrupt handling calls `ixgbe_ptp_check_pps_event`, and watchdog/service tasks call overflow and hang checks. MAC reset and suspend/resume paths call `ixgbe_ptp_reset`, `ixgbe_ptp_suspend`, and `ixgbe_ptp_stop`.

## Risks
- Timecounter and cyclecounter state must be protected by `tmreg_lock`; inconsistent reads during counter reconfiguration would corrupt PHC time.
- 82599/X540 counter overflow periods are short enough that watchdog servicing is required.
- Only one TX timestamp can be in flight; missed valid bits require timeout cleanup to avoid permanently blocking future timestamps.
- RX timestamp registers can latch if hardware drops a timestamped packet, requiring the hang recovery path.
- RX filter requests are broadened for hardware constraints, so user-visible config may differ from requested config.

## Test and Build Signals
Build signals include compiling with PTP clock support and all supported MAC cases. Runtime validation should cover `phc2sys`/`ptp4l` clock registration, `SIOCSHWTSTAMP` filter transitions, TX timestamp completion and timeout cleanup, RX register and packet timestamp paths, PPS enable/disable on supported hardware, reset/resume preservation of timestamp config, and link-speed changes on 82599/X540.
