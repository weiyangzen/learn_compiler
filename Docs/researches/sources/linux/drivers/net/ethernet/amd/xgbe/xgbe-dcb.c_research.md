# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-dcb.c

## Purpose

This file provides the driver Data Center Bridging netlink operations. It accepts IEEE 802.1Qaz ETS and PFC configuration from the networking stack, validates it against hardware traffic-class capacity, stores the selected policy in `xgbe_prv_data`, and asks the hardware layer to reprogram traffic classes, FIFO allocation, and flow-control behavior.

## Important APIs/Data Structures

- `xgbe_get_dcbnl_ops()` returns the file's `struct dcbnl_rtnl_ops` table for registration by the netdev setup code.
- `xgbe_dcb_ieee_getets()` and `xgbe_dcb_ieee_setets()` expose `struct ieee_ets` state, including `ets_cap`, `tc_tx_bw`, `tc_tsa`, and `prio_tc`.
- `xgbe_dcb_ieee_getpfc()` and `xgbe_dcb_ieee_setpfc()` expose `struct ieee_pfc` state, including `pfc_cap`, `pfc_en`, `mbc`, and `delay`.
- `pdata->ets`, `pdata->pfc`, `pdata->num_tcs`, and `pdata->hw_feat.tc_cnt` are the central state fields.
- Hardware integration occurs through `pdata->hw_if.config_dcb_tc(pdata)` and `pdata->hw_if.config_dcb_pfc(pdata)`.

## Control Flow

- ETS get fills the supported TC count and copies stored ETS policy if one exists.
- ETS set logs the requested per-TC algorithm and bandwidth, determines the highest requested TC from priority mappings and non-empty TC entries, rejects unsupported TSA algorithms, and enforces that ETS-weighted traffic classes sum to 100 percent when any ETS class is configured.
- If validation succeeds, ETS state is lazily allocated with `devm_kzalloc`, copied into `pdata->ets`, `pdata->num_tcs` is set to `max_tc + 1`, and the hardware traffic-class programming callback is invoked.
- PFC get reports supported TC count and copies the stored PFC enable mask and timing values if configured.
- PFC set rejects enable bits outside the hardware traffic-class count, lazily allocates `pdata->pfc`, copies the policy, and invokes the hardware PFC callback.
- DCBX get/set only permits host-controlled IEEE DCBX. Any request that adds unsupported bits or omits required supported bits is rejected with nonzero return.

## Dependencies

- Kernel DCB netlink types and constants come from `<net/dcbnl.h>`, especially `struct dcbnl_rtnl_ops`, `struct ieee_ets`, `struct ieee_pfc`, `IEEE_8021QAZ_MAX_TCS`, and TSA constants.
- Netdev private state is retrieved with `netdev_priv()` and interpreted as `struct xgbe_prv_data` from `xgbe.h`.
- Hardware capacity is read from `pdata->hw_feat.tc_cnt`, populated by hardware feature discovery elsewhere.
- Memory lifetime uses device-managed allocation through `devm_kzalloc(pdata->dev, ...)`.

## Integration Points

- The netdev registration path consumes `xgbe_get_dcbnl_ops()` to wire DCBNL operations into rtnetlink.
- `xgbe-dev.c` consumes `pdata->ets` and `pdata->pfc` in DCB traffic-class mapping, MTL scheduling, FIFO sizing, PFC queue identification, and flow-control register programming.
- `xgbe-drv.c` also offers `ndo_setup_tc`, which can set `pdata->num_tcs`; this DCB path additionally defines priority-to-TC and ETS/PFC policy.
- Userspace tools such as `dcb` or `lldptool` reach these callbacks through standard DCB netlink operations.

## Risks

- ETS validation only accepts strict priority and ETS algorithms. Any userspace request for another IEEE TSA mode is rejected.
- ETS bandwidth must total exactly 100 across ETS traffic classes. Partial or rounded configurations fail with `-EINVAL`.
- PFC enablement is limited strictly to hardware-reported traffic classes. Bad feature reporting or stale `tc_cnt` would reject valid configurations or allow invalid ones.
- Hardware callbacks are invoked immediately after state updates. If the device is running, `config_dcb_pfc()` changes RX FIFO/flow-control state and temporarily stops queues, so race coverage matters.
- The file stores the full userspace ETS/PFC structs, so future kernel struct semantics must remain compatible with the hardware programming assumptions in `xgbe-dev.c`.

## Test/Build Signals

- Build signal: requires DCBNL symbols and the XGBE hardware interface callbacks to match their declared signatures.
- Validation signal: unsupported TSA, too many traffic classes, non-100 ETS weights, and unsupported PFC bits should return `-EINVAL`.
- Runtime signal: successful ETS configuration should update `num_tcs` and cause netdev TC queue/prio mappings to change through `config_dcb_tc`.
- Runtime signal: successful PFC configuration should reconfigure RX FIFO thresholds and MAC/MTL flow control without losing link or wedging queues.
