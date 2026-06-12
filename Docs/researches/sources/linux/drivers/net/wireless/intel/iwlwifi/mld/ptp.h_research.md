# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ptp.h

## Purpose

This header defines the PTP state stored in `struct iwl_mld` and declares the MLD PTP lifecycle and timestamp-adjustment helpers.

## Important APIs/Data Structures

- `struct ptp_data` stores the registered PHC pointer, `ptp_clock_info`, spinlock, current time delta, frequency scale state, last GP2 read, wrap counter, and delayed work.
- `iwl_mld_ptp_init()` registers and initializes the PHC.
- `iwl_mld_ptp_remove()` unregisters and clears PTP state.
- `iwl_mld_ptp_get_adj_time()` converts GP2-derived base time to adjusted PHC time.

## Control Flow

The header documents the lock-protected fields used by `ptp.c`. Lifecycle callers initialize PTP data once during device setup and remove it during teardown. Timestamp users call the adjustment helper while holding `ptp_data.lock`.

## Dependencies

It includes `<linux/ptp_clock_kernel.h>` and relies on delayed work, spinlock, and MLD definitions supplied by surrounding driver includes.

## Integration Points

`ptp.c` implements all functions. `rx.c` uses the adjustment helper for monitor-mode radiotap timestamps. Driver setup/teardown owns PHC registration lifetime.

## Risks

The comment for `dwork` says "workarounds" but the implementation tracks wraparounds; users should read the implementation for exact behavior. Locking is crucial because delta, scale, and wrap state are updated together.

## Test/Build Signals

Compilation verifies Linux PTP API availability and prototype alignment. Runtime signals include PHC index registration logs and successful adjusted timestamps in monitor mode.
