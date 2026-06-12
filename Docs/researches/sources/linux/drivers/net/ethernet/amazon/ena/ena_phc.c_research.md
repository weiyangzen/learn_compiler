# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_phc.c

## Purpose
`ena_phc.c` implements ENA PTP hardware clock integration. It conditionally initializes device PHC support, registers a PTP clock with the kernel, exposes timestamp reads, and tears the PHC down during device lifecycle transitions.

## Important APIs/data structures
The main structure is `struct ena_phc_info` from `ena_phc.h`, holding `ptp_clock_info`, registered `ptp_clock`, adapter pointer, spinlock, and enabled flag.

Public functions are `ena_phc_enable()`, `ena_phc_is_enabled()`, `ena_phc_is_active()`, `ena_phc_alloc()`, `ena_phc_free()`, `ena_phc_init()`, `ena_phc_destroy()`, and `ena_phc_get_index()`. The PTP callbacks support `gettimex64`; `adjtime`, `adjfine`, `settime64`, and feature enable return `-EOPNOTSUPP`.

## Control flow
Allocation creates `adapter->phc_info`. A kernel/devlink parameter can call `ena_phc_enable()` to mark PHC desired. `ena_phc_init()` checks device support with `ena_com_phc_supported()`, checks the enabled flag, initializes/configures PHC in the ENA communication layer, then registers a PTP clock. Timestamp reads lock `phc_info->lock`, sample system pre/post timestamps, call `ena_com_phc_get_timestamp()`, unlock, and convert nanoseconds to `timespec64`.

Destruction unregisters the PTP clock unless a reset is in progress, preserving the PHC index across resets, and calls `ena_com_phc_destroy()`. Failed initialization disables the feature and tells devlink to disable the PHC parameter.

## Dependencies
This file depends on Linux PCI and PTP clock APIs, ENA adapter state from `ena_netdev.h`, ENA PHC command helpers from the communication layer, and ENA devlink helpers for parameter rollback.

## Integration points
`ena_netdev.c` calls `ena_phc_init()` during device initialization, `ena_phc_destroy()` during device destruction, and `ena_phc_free()` during final shutoff. `ena_ethtool.c` reports `ena_phc_get_index()` in timestamp info. Devlink parameter handling can enable or disable PHC through this module.

## Risks
PHC only supports read operations; users expecting clock adjustment or settime receive `-EOPNOTSUPP`. Reset handling intentionally keeps the PTP registration active, so destroy logic must distinguish reset from final removal. Timestamp correctness depends on serializing device timestamp reads with the spinlock and taking system pre/post timestamps around the device command.

## Test/build signals
Build signal is successful compilation when PTP clock support is available through driver dependencies. Runtime signals include `ethtool -T` reporting a valid PHC index when supported and enabled, timestamp reads succeeding through the PTP class device, unsupported adjustment operations failing cleanly, PHC index stability across ENA resets, and PHC unregistration on remove/shutdown.
