# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_clsf.h

## Purpose
This header declares enic classifier/RFS helper functions and provides timer start/stop wrappers for accelerated receive flow steering.

## Important APIs/data structures
It declares `enic_addfltr_5t`, `enic_delfltr`, `enic_rfs_flw_tbl_init`, `enic_rfs_flw_tbl_free`, `htbl_fltr_search`, and, under `CONFIG_RFS_ACCEL`, `enic_rx_flow_steer` and `enic_flow_may_expire`. `ENIC_CLSF_EXPIRE_COUNT` limits how many hash buckets the expiry timer scans per run. Inline `enic_rfs_timer_start` initializes and arms the timer; `enic_rfs_timer_stop` deletes it synchronously. Without RFS acceleration those inline functions are no-ops.

## Control flow
The header contributes conditional control flow through compile-time no-op timer helpers. When RFS acceleration is compiled in, start sets up `enic->rfs_h.rfs_may_expire` and schedules it for `HZ/4`; stop synchronously deletes the timer.

## Dependencies
It includes `vnic_dev.h` and `enic.h`, thereby depending on enic private state and vNIC command types. It also depends on timer APIs and netdevice/skb types via included headers and guarded prototypes.

## Integration points
`enic_clsf.c` implements the declarations. `enic_main.c` uses the timer helpers during open/close or table lifecycle, and `enic_ethtool.c` uses lookup functions to report classifier state.

## Risks
Timer helpers are conditional on `CONFIG_RFS_ACCEL`; callers must not assume timer activity in non-RFS builds. The header includes `enic.h`, which already references classifier structures, so include-order changes can create circular dependency issues if not handled carefully.

## Test/build signals
Build signals are clean compilation with `CONFIG_RFS_ACCEL=y` and disabled. Runtime signals for RFS builds include periodic timer activity and successful synchronous timer deletion during teardown.
