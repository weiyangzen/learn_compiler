# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.c

## Purpose

`ixgbe_dcb.c` contains chip-independent Data Center Bridging helper logic. It translates CEE and IEEE DCB configuration into traffic-class credit arrays, priority mappings, priority-flow-control bitmasks, and then dispatches to 82598 or 82599-style hardware register programming functions.

## Important APIs and Data Structures

The file operates on `struct ixgbe_dcb_config`, `struct tc_configuration`, `struct tc_bw_alloc`, `struct ieee_ets`, and `struct ixgbe_hw`. Key APIs are `ixgbe_dcb_calculate_tc_credits`, unpack helpers for PFC/refill/max/BWG/priority/user-priority mapping, `ixgbe_dcb_get_tc_from_up`, `ixgbe_dcb_hw_config`, `ixgbe_dcb_hw_pfc_config`, `ixgbe_dcb_hw_ets`, `ixgbe_dcb_hw_ets_config`, and `ixgbe_dcb_read_rtrup2tc`.

The static `ixgbe_ieee_credits` helper calculates IEEE ETS refill and max credits directly from per-TC bandwidth percentages, without CEE bandwidth groups.

## Control Flow

For CEE-style DCB, callers calculate credits with `ixgbe_dcb_calculate_tc_credits`. The function finds the smallest nonzero link percentage across traffic classes, derives a multiplier large enough for the max frame size, writes each TC's link percentage, refill credits, max data credits, and, for Tx, descriptor max credits. The 82598 path has a special TSO minimum credit adjustment.

`ixgbe_dcb_hw_config` unpacks a CEE config into flat arrays: `pfc_en`, `refill`, `max`, `bwgid`, `ptype`, and `prio_tc`. It then switches on `hw->mac.type`, routing 82598EB to `ixgbe_dcb_hw_config_82598` and 82599/X540/X550/X550EM families to `ixgbe_dcb_hw_config_82599`. Unsupported MACs fall through with success and no programming.

For IEEE ETS, `ixgbe_dcb_hw_ets` maps IEEE TSA values into the CEE-style `prio_type` array, rejects unsupported TSA values, computes credits from `ets->tc_tx_bw`, and calls `ixgbe_dcb_hw_ets_config`. The ETS config dispatcher programs Rx arbiter, Tx descriptor arbiter, and Tx data arbiter for the relevant chip family. PFC-only reconfiguration uses `ixgbe_dcb_hw_pfc_config`.

## Dependencies

The file includes `ixgbe.h`, `ixgbe_type.h`, `ixgbe_dcb.h`, `ixgbe_dcb_82598.h`, and `ixgbe_dcb_82599.h`. It depends on DCB constants such as `MAX_TRAFFIC_CLASS`, `MAX_USER_PRIORITY`, `DCB_CREDIT_QUANTUM`, `MAX_CREDIT_REFILL`, `MAX_CREDIT`, and `MINIMUM_CREDIT_FOR_TSO`, plus IEEE 802.1Qaz constants from the Linux DCB headers exposed through `ixgbe_dcb.h`.

## Integration Points

`ixgbe_dcb_nl.c` calls these helpers after netlink DCB settings are changed. The chip-specific DCB files implement the final register writes. The adapter setup and traffic-class configuration code supplies `max_frame`, active TC counts, and `struct ixgbe_dcb_config` contents. `ixgbe_dcb_read_rtrup2tc` lets IEEE ETS setup initialize software priority maps from existing hardware state on 82599-family devices.

## Risks

Credit calculation relies on prior validation: the comment explicitly says it should run only after configuration rules are checked. If all bandwidth percentages are zero, the initial `min_percent` value remains 100, which avoids division by zero but may hide invalid policy if validation was skipped. Unsupported MAC types silently return success from some dispatcher paths, so callers must know whether DCB is actually available. IEEE TSA support is intentionally narrow: only strict and ETS are accepted.

## Test and Build Signals

Build signals include successful compilation with DCB enabled and both 82598 and 82599 DCB objects linked. Runtime signals include correct TC bandwidth distribution, no Tx starvation with TSO on 82598, valid user-priority-to-TC maps, correct behavior when IEEE ETS uses unsupported TSA values, and successful reconfiguration through DCB netlink without register programming errors.
