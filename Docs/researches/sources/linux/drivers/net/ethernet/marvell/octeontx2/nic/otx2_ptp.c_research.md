# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.c

## Purpose

`otx2_ptp.c` implements the RVU NIC PTP hardware clock integration. It registers a PHC, translates hardware timestamps, supports time get/set/adjust/frequency adjust, periodic output, external timestamp polling, and CN10K one-step timestamp synchronization support through mailbox operations.

## Important APIs and Data Structures

The exported APIs are `otx2_ptp_init`, `otx2_ptp_destroy`, `otx2_ptp_clock_index`, and `otx2_ptp_tstamp2time`.

`struct otx2_ptp` contains `ptp_clock_info`, the registered `ptp_clock`, owner NIC, optional `cyclecounter` and `timecounter`, delayed work for external timestamp polling and one-step sync, threshold/last timestamp state, pin description, timestamp conversion callbacks, and cached one-step timestamp/base-nanosecond values.

Mailbox operations use `PTP_OP_GET_CLOCK`, `PTP_OP_SET_CLOCK`, `PTP_OP_ADJTIME`, `PTP_OP_ADJFINE`, `PTP_OP_GET_TSTMP`, `PTP_OP_SET_THRESH`, `PTP_OP_PPS_ON`, and `ptp_get_cap`.

## Control Flow

Initialization skips LBK VFs, probes PTP availability by requesting the clock over mailbox, allocates `struct otx2_ptp`, initializes the pin and `ptp_clock_info`, detects whether hardware supports atomic timestamp updates, and selects either direct hardware time operations or timecounter-backed operations.

If atomic updates are supported, get/set/adjtime are direct mailbox operations and timestamp-to-time conversion is identity. Otherwise, the driver initializes a 64-bit cyclecounter whose read callback queries the hardware clock and uses `timecounter_cyc2time`.

After registering the PTP clock, the driver selects timestamp conversion callbacks based on device family: OcteonTX2 uses endian conversion for Rx and identity for Tx, while newer devices use the CN10K seconds/nanoseconds split conversion.

PTP enable requests handle external timestamp polling and periodic output. External timestamp support polls `PTP_OP_GET_TSTMP` every 200 ms, emits a `PTP_CLOCK_EXTTS` event when the timestamp changes, and adjusts the hardware threshold. One-step sync work periodically reads the clock and caches converted nanoseconds and base nanoseconds.

Destroy cancels sync work, unregisters the PTP clock, frees state, and clears `pfvf->ptp`.

## Dependencies

The file includes Linux module support, `otx2_common.h`, and `otx2_ptp.h`. It depends on the Linux PTP clock framework, timecounter/cyclecounter APIs, delayed work, and RVU mailbox PTP message definitions. It shares the NIC mailbox mutex with other control-plane operations.

## Integration Points

`otx2_pf.c` calls `otx2_ptp_init` during probe, `otx2_ptp_destroy` during remove and probe cleanup, and uses PTP state when configuring hardware timestamping. `otx2_ethtool.c` reports timestamp capabilities and PHC index via `otx2_ptp_clock_index`. Rx/Tx paths can use conversion callbacks and `otx2_ptp_tstamp2time` declared in `otx2_ptp.h`.

## Risks

Several helper functions return zero timestamps on mailbox errors, which can look like a valid epoch time to callers. Locking is inconsistent by design: some functions take `mbox.lock` internally, while others expect callers to hold it; changes must avoid double-locking or unlocked mailbox access.

External timestamp handling is polling-based, so event latency is expected and threshold updates depend on timestamp modulo arithmetic. Destroy cancels `synctstamp_work` but not `extts_work` directly; callers should ensure external timestamp requests are disabled or no longer reachable before teardown.

The atomic-update capability path changes both PHC operations and timestamp conversion semantics. Any firmware capability mismatch would affect all timestamp users.

## Test and Build Signals

Signals include successful PHC registration, valid `ethtool -T` PHC index, `phc2sys`/`testptp` get/set/adjtime/adjfine behavior, PPS/perout mailbox success, external timestamp events when configured, timestamp conversion correctness on OTX2 versus CN10K/CN20K devices, and clean PTP teardown during driver remove. Error-path testing should cover missing PTP block and mailbox failures.
