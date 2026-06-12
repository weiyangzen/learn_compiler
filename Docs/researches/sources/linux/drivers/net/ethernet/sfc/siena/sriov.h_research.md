# Research: sources/linux/drivers/net/ethernet/sfc/siena/sriov.h

## Purpose
This Siena-local `sriov.h` provides inline netdev-facing SR-IOV VF configuration wrappers for the Siena driver when `CONFIG_SFC_SIENA_SRIOV` is enabled.

## Important APIs/data structures
- `efx_sriov_set_vf_mac()`, `efx_sriov_set_vf_vlan()`, `efx_sriov_set_vf_spoofchk()`, `efx_sriov_get_vf_config()`, and `efx_sriov_set_vf_link_state()` adapt `struct net_device` calls to `efx->type->sriov_*` callbacks.
- VLAN validation checks `VLAN_VID_MASK`, VLAN priority range, and only accepts `ETH_P_8021Q` as the VLAN protocol.

## Control flow
Each inline retrieves `struct efx_nic *` via `netdev_priv(net_dev)`, checks whether the relevant NIC-type callback exists, and returns either the callback result or `-EOPNOTSUPP`. VLAN setup performs validation before invoking the hardware callback.

## Dependencies
The header depends on `net_driver.h`, VLAN constants, Ethernet protocol constants, and the Siena `struct efx_nic_type` callback layout.

## Integration points
These wrappers are intended for netdev ops/ndo SR-IOV hooks in the Siena driver. For Siena A0, the callback functions are installed by `siena.c` when SR-IOV support is configured.

## Risks
The entire wrapper set is guarded by `CONFIG_SFC_SIENA_SRIOV`; users must ensure declarations are visible only under the same config. The `set_vf_link_state` wrapper can return `-EOPNOTSUPP` for Siena because the listed Siena SR-IOV backend exposes no corresponding implementation in this subset.

## Test/build signals
Build signal is successful inlining against the NIC type callback members. Runtime signals are netlink/iproute2 VF configuration operations returning callback errors such as `-EINVAL`, `-EPROTONOSUPPORT`, or `-EOPNOTSUPP`.
