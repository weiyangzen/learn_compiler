# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.h

## Purpose

`ixgbe_dcb.h` defines the generic ixgbe Data Center Bridging configuration model and declares the chip-independent DCB helper APIs. It is the shared contract between netlink-facing DCB code, common DCB calculation logic, and chip-specific register programming code.

## Important APIs and Data Structures

The key data structure is `struct ixgbe_dcb_config`. It contains capability flags, configured traffic-class counts, `tc_config[MAX_TRAFFIC_CLASS]`, bandwidth group percentages for Tx and Rx, PFC mode state, a version field, and link speed for validation. Each traffic class is represented by `struct tc_configuration`, which contains Tx and Rx `struct tc_bw_alloc` paths, a PFC setting, descriptor credit max, and TC number.

`struct tc_bw_alloc` stores bandwidth-group ID, bandwidth-group percentage, derived link percentage, user-priority bitmap, data refill/max credits, and strict-priority type. `enum strict_prio_type` distinguishes no strict priority, group strict priority, and link strict priority. `enum dcb_pfc_type` distinguishes disabled/full/Tx/Rx PFC states. `struct dcb_support` and `struct dcb_num_tcs` describe capabilities and active TC counts.

Declared APIs include unpack helpers, `ixgbe_dcb_get_tc_from_up`, credit calculation, CEE hardware configuration, IEEE ETS configuration, PFC configuration, and reading hardware UP-to-TC mapping.

## Control Flow

The header does not implement runtime control flow, but its declarations imply the DCB pipeline. Software builds or receives an `ixgbe_dcb_config`; validation and credit calculation populate derived fields; unpack helpers flatten per-TC state into register-programming arrays; hardware dispatchers apply those arrays to the correct MAC family. IEEE ETS follows a parallel path through `struct ieee_ets` and direct ETS hardware configuration.

## Dependencies

The file includes `<linux/dcbnl.h>` for Linux DCB netlink and IEEE DCB structures, and `ixgbe_type.h` for hardware types and `MAX_TRAFFIC_CLASS`. Constants in this file are consumed by `ixgbe_dcb.c`, `ixgbe_dcb_nl.c`, and chip-specific DCB files.

## Integration Points

`ixgbe_dcb_nl.c` stores CEE settings in `adapter->dcb_cfg` and `adapter->temp_dcb_cfg` using these structures. `ixgbe_dcb.c` reads and derives fields from them. `ixgbe_dcb_82598.c` and `ixgbe_dcb_82599.c` consume the unpacked arrays declared here. Flow-control and traffic-class setup elsewhere in the driver rely on `pfc_mode_enable`, `num_tcs`, and the UP-to-TC mapping.

## Risks

The header exposes fixed sizes: 8 packet buffers, 8 user priorities, 8 bandwidth groups, and max traffic classes from the ixgbe type layer. Incorrect assumptions about those bounds can cause invalid array indexing in callers. Error codes are ixgbe-specific negative constants, so callers must not confuse them with all Linux errno values. Some fields are derived rather than configured, such as `link_percent` and credit values; stale values are possible if callers mutate bandwidth settings without recalculating credits.

## Test and Build Signals

Build coverage should verify that DCB netlink, generic DCB, and both hardware-specific DCB implementations agree on structure layouts and constants. Runtime signals include correct reporting of DCB capabilities, stable TC count handling, valid CEE and IEEE configuration application, and no out-of-range priority or TC indexing when userspace sends DCB netlink updates.
