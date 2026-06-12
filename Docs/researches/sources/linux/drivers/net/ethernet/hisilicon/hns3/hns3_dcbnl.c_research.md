# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_dcbnl.c

## Purpose
`hns3_dcbnl.c` adapts Linux DCBNL netdevice operations to HNS3 AE-provided DCB operations. It exposes IEEE ETS, PFC, application priority, and DCBX callbacks for PF netdevs when DCB support is present.

## Important APIs/data structures
- Static `hns3_dcbnl_ops` is the `struct dcbnl_rtnl_ops` table installed on the netdev.
- Wrapper functions implement `ieee_getets`, `ieee_setets`, `ieee_getpfc`, `ieee_setpfc`, `ieee_setapp`, `ieee_delapp`, `getdcbx`, and `setdcbx`.
- `hns3_dcbnl_setup()` is the exported setup entry. It attaches `hns3_dcbnl_ops` to `handle->kinfo.netdev` only for non-VF handles with non-NULL `dcb_ops`.
- The actual hardware behavior is delegated to `handle->kinfo.dcb_ops`, whose type is defined in `hnae3.h`.

## Control flow
Each IEEE operation retrieves the HNAE3 handle with `hns3_get_handle(ndev)`, rejects calls while the NIC is resetting with `-EBUSY`, checks whether the matching DCB callback exists, and delegates to it. If a callback is missing, the wrapper returns `-EOPNOTSUPP`.

DCBX get/set wrappers are similar but do not check reset state. `getdcbx` returns 0 when unsupported; `setdcbx` returns 1 to signal failure when unsupported. Setup exits without changing the netdev if DCB ops are missing or the handle represents a VF; otherwise it assigns `dev->dcbnl_ops`.

## Dependencies
The file depends on `hnae3.h` for `struct hnae3_handle`, DCB ops, and VF flag definitions. It depends on `hns3_enet.h` for `hns3_get_handle()` and `hns3_nic_resetting()`. It also depends on Linux DCBNL types such as `struct ieee_ets`, `struct ieee_pfc`, `struct dcb_app`, and `struct dcbnl_rtnl_ops`.

## Integration points
- Netdev registration/setup code calls `hns3_dcbnl_setup()` after the handle and `kinfo.netdev` are valid.
- Hardware-specific PF code populates `handle->kinfo.dcb_ops`; this adapter never programs firmware directly.
- Linux DCB tooling reaches these methods through `net_device->dcbnl_ops`.

## Risks
- The wrappers assume `handle->kinfo.dcb_ops` remains valid once installed. Teardown ordering must clear/remove netdev exposure before freeing ops backing state.
- DCBX get/set lack reset checks while IEEE operations include them; this may be intentional but should be reviewed if DCBX callbacks touch reset-sensitive hardware.
- VF handles are deliberately excluded. Accidentally setting `HNAE3_SUPPORT_VF` incorrectly could expose unsupported PF-only DCB controls.
- Return conventions differ between IEEE methods (`-EOPNOTSUPP`) and `setdcbx` (`1` on failure), following DCBNL expectations.

## Test/build signals
- Build signals include successful compilation against current `struct dcbnl_rtnl_ops` member names and HNS3 handle helpers.
- Runtime signals include DCBNL operations appearing only on PF netdevs, correct `-EBUSY` during reset for IEEE operations, and delegation to AE DCB callbacks.
- Useful validation includes `dcb`/`lldptool` ETS/PFC queries and set attempts, plus VF checks confirming no DCBNL ops are installed.
