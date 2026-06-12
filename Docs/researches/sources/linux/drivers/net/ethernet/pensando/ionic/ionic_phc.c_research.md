# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_phc.c

## Purpose

`ionic_phc.c` implements PTP hardware clock and hardware timestamp configuration for the Ionic LIF. It translates Linux hwtstamp requests into Ionic TX modes/RX packet classes, creates or reuses timestamp queues through `ionic_lif.c`, programs timestamp filters/modes, registers a PTP clock, reads the device timestamp counter, and keeps firmware PHC state synchronized.

## Important APIs/Data Structures

- Timestamp config entry points: `ionic_hwstamp_set()`, `ionic_hwstamp_get()`, `ionic_lif_hwstamp_replay()`, and `ionic_lif_hwstamp_recreate_queues()`.
- Translation helpers: `ionic_hwstamp_tx_mode()` maps Linux `HWTSTAMP_TX_*` values to Ionic `IONIC_TXSTAMP_*`; `ionic_hwstamp_rx_filt()` maps Linux RX filters to Ionic packet class masks.
- PHC read/sync helpers: `ionic_hwstamp_read()`, `ionic_cc_read()`, `ionic_setphc_cmd()`, and `ionic_lif_phc_ktime()`.
- PTP callbacks: `ionic_phc_adjfine()`, `ionic_phc_adjtime()`, `ionic_phc_settime64()`, `ionic_phc_gettimex64()`, and `ionic_phc_aux_work()`.
- Registration/lifetime APIs: `ionic_lif_alloc_phc()`, `ionic_lif_register_phc()`, `ionic_lif_unregister_phc()`, and `ionic_lif_free_phc()`.
- The implementation operates on `struct ionic_phc` declared in `ionic_lif.h`, including `cyclecounter`, `timecounter`, saved `kernel_hwtstamp_config`, PTP info, and synchronization locks.

## Control Flow

`ionic_hwstamp_set()` locks `lif->queue_lock`, then `ionic_lif_hwstamp_set_ts_config()` validates PHC presence, translates requested TX/RX settings, checks negotiated device feature masks, creates special TX/RX timestamp queues as needed, programs TX timestamp mode, installs or removes RX steering filters, optionally reconfigures all RX queues for RX-all timestamping, and saves the accepted config. On programming errors it attempts to roll back TX/RX mode changes while leaving special queues allocated but unused.

Firmware reset recovery uses two paths. `ionic_lif_hwstamp_recreate_queues()` recreates special queues after normal queue storage has been freed. `ionic_lif_hwstamp_replay()` calls the same config setter with `new_ts == NULL`, which replays the saved request after clearing cached current state.

PHC reads use the hardware timestamp register pair. `ionic_hwstamp_read()` discards a staged low read, samples high/low with optional system timestamp bracketing, and rereads low if high changed. PTP adjustment callbacks update the software timecounter under `phc->lock`, post `IONIC_CMD_LIF_SETPHC` through AdminQ, drop the spinlock, and then wait for completion. Aux work periodically refreshes the point-in-time basis and sends it to firmware.

`ionic_lif_alloc_phc()` validates hardware timestamp registers and feature support, initializes the cyclecounter from device identity mask/mult/shift, adjusts multiplier/shift for precision and wrap safety, initializes the timecounter to real time, computes a safe aux work delay, and fills `ptp_clock_info`. Registration occurs later once NIC timestamp features are enabled.

## Dependencies

The file depends on Linux netdevice, hwtstamp, PTP clock, cyclecounter/timecounter, and kernel time APIs. Internal dependencies are `ionic.h`, `ionic_bus.h`, `ionic_lif.h`, and `ionic_ethtool.h`. It relies on `ionic_lif.c` for special queue creation, RX filter programming, RX-all queue reconfiguration, TX timestamp mode programming, and AdminQ post/wait APIs.

## Integration Points

- Netdev hwtstamp operations in `ionic_netdev_ops` call `ionic_hwstamp_get()` and `ionic_hwstamp_set()`.
- `ionic_lif_register()` and `ionic_lif_unregister()` register/unregister the PHC.
- LIF allocation/free calls `ionic_lif_alloc_phc()` and `ionic_lif_free_phc()`.
- Firmware reset recovery in `ionic_lif.c` calls timestamp replay/recreate helpers.
- RX/TX data-path timestamp conversion can call `ionic_lif_phc_ktime()` to convert device ticks to kernel time.

## Risks

- PTP operations are rejected during firmware reset; callers must handle `-EBUSY` and resynchronize after upgrade/restart.
- `ionic_lif_hwstamp_set_ts_config()` nests queue and PHC config locks and can reconfigure live queues, so lock ordering and rollback behavior are important.
- Unsupported RX filters may degrade to `HWTSTAMP_FILTER_ALL`, causing broader RX timestamp queue use.
- Cyclecounter multiplier/shift adjustment must avoid overflow while preserving enough wrap margin for old timestamp detection.
- `ionic_setphc_cmd()` posts AdminQ while holding `phc->lock` and waits after dropping it; changing this sequencing can deadlock or reorder PHC updates.

## Test/Build Signals

- Build requires PTP-enabled configuration for this file path; `ionic_lif.h` supplies stubs when disabled.
- Runtime tests should cover `ethtool -T`, hwtstamp set/get for TX off/on/onestep modes, RX PTP/NTP/all filters, and unsupported filter fallback.
- PHC tests should exercise `phc2sys`/`ptp4l` style gettime, settime, adjtime, adjfine, and periodic aux worker operation.
- Recovery tests should enable timestamping, force firmware reset/restart, and verify queue recreation plus timestamp config replay.
