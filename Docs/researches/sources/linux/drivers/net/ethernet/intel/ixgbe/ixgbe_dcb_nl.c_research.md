# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_nl.c

## Purpose

`ixgbe_dcb_nl.c` implements ixgbe's Linux DCB netlink operations. It bridges userspace DCB configuration requests to the driver's CEE and IEEE DCB state, applies ETS and PFC changes to hardware, handles DCBX mode transitions, and integrates DCB application priority changes with FCoE and SR-IOV behavior.

## Important APIs and Data Structures

The file exports `const struct dcbnl_rtnl_ops ixgbe_dcbnl_ops`, populated with callbacks for IEEE ETS/PFC/app operations, legacy CEE PG/PFC operations, DCB state, capabilities, TC counts, and DCBX mode. The main software state lives in `struct ixgbe_adapter`: `dcb_cfg`, `temp_dcb_cfg`, `dcb_set_bitmap`, `dcbx_cap`, `ixgbe_ieee_ets`, `ixgbe_ieee_pfc`, `hw_tcs`, `default_up`, VF state, and optional FCoE state.

Important helpers include `ixgbe_copy_dcb_cfg`, `ixgbe_dcbnl_devreset`, and `ixgbe_dcbnl_set_all`. Change bit definitions (`BIT_PFC`, `BIT_PG_RX`, `BIT_PG_TX`, `BIT_APP_UPCHG`) drive hardware update decisions.

## Control Flow

Legacy CEE setters write requested values into `adapter->temp_dcb_cfg`. `ixgbe_dcbnl_set_all` first requires CEE DCBX mode, copies changed fields into `adapter->dcb_cfg` with `ixgbe_copy_dcb_cfg`, and accumulates a change bitmap. If PG Tx/Rx changed, it recalculates Tx and Rx credits, unpacks arrays, programs ETS through `ixgbe_dcb_hw_ets_config`, updates netdev priority-to-TC maps, and reports a reset-requiring hardware change. If PFC changed, it either programs DCB PFC or falls back to normal link flow control, then refreshes Rx drop behavior. If FCoE application priority changed, it updates FCoE UP and resets the device.

IEEE ETS setup allocates `adapter->ixgbe_ieee_ets` lazily, initializes unknown priority mappings, reads current hardware UP-to-TC mapping when possible, validates requested max TC against configured capability, adjusts TC count through `ixgbe_setup_tc` or resets when only the map changed, and calls `ixgbe_dcb_hw_ets`.

IEEE PFC setup allocates storage lazily, uses the ETS priority map, copies the requested PFC settings, programs PFC or normal flow control, and updates Rx drop behavior. IEEE app set/delete delegates to kernel DCB helpers, then handles FCoE and default-priority app special cases. DCBX mode changes reject unsupported LLD-managed or combined CEE+IEEE modes, set defaults, then apply IEEE, CEE, or single-TC fallback behavior.

## Dependencies

The file includes `ixgbe.h`, `<linux/dcbnl.h>`, `ixgbe_dcb_82598.h`, `ixgbe_dcb_82599.h`, and `ixgbe_sriov.h`. It depends on Linux DCB helpers such as `dcb_getapp`, `dcb_ieee_setapp`, `dcb_ieee_delapp`, and `dcb_ieee_getapp_mask`, netdev TC helpers, ixgbe traffic-class setup, interrupt-scheme reset helpers, SR-IOV VMVIR programming, and optional `IXGBE_FCOE` blocks.

## Integration Points

The `ixgbe_dcbnl_ops` table is attached to the netdev so userspace tools can query and change DCB configuration. Hardware programming flows into `ixgbe_dcb.c` and then 82598/82599-specific DCB files. Device reset and TC changes integrate with netdev open/stop paths, interrupt allocation, queue layout, FCoE offloads, VF default priority handling, and Rx drop policy.

## Risks

CEE and IEEE modes are mutually exclusive in this implementation; allowing mixed modes would corrupt assumptions about stored state. `ixgbe_dcbnl_ieee_setpfc` assumes `adapter->ixgbe_ieee_ets` exists before dereferencing its `prio_tc` map; callers normally set ETS first, but mode transitions must preserve that ordering. Several changes trigger device reset, so race handling depends on `__IXGBE_RESETTING` and netdev state checks. Userspace-provided TC mappings and app priorities must stay within DCB limits. Optional FCoE paths alter reset behavior and priority selection.

## Test and Build Signals

Build signals include compiling with DCB enabled, with and without `IXGBE_FCOE`, and with SR-IOV support. Runtime signals include `dcbnl` capability queries, CEE PG/PFC set-all behavior, IEEE ETS/PFC set/get round trips, DCBX mode switching, TC count changes through `ixgbe_setup_tc`, correct netdev priority maps, VF default UP updates, and no reset deadlocks when netdev is running.
