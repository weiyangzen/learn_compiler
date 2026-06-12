# Research: sources/linux/drivers/net/ethernet/sfc/sriov.c

## Purpose
This non-Siena `sriov.c` implements generic SFC netdev SR-IOV wrapper functions. It adapts netdev VF configuration operations to NIC-type callbacks in `struct efx_nic_type`.

## Important APIs/data structures
- `efx_sriov_set_vf_mac()`, `efx_sriov_set_vf_vlan()`, `efx_sriov_set_vf_spoofchk()`, `efx_sriov_get_vf_config()`, and `efx_sriov_set_vf_link_state()` are the exported wrapper functions.
- VLAN handling validates VID and QoS ranges and only supports `ETH_P_8021Q`.
- Each function retrieves the private NIC with `efx_netdev_priv(net_dev)`.

## Control flow
Each wrapper checks for a matching callback in `efx->type`. If present, it validates inputs where needed and delegates to the callback. If absent, it returns `-EOPNOTSUPP`.

## Dependencies
The file depends on `net_driver.h`, `nic.h`, and `sriov.h` for NIC type declarations, netdev private access, VLAN constants, and prototypes.

## Integration points
Netdev ops use these wrappers for PF SR-IOV controls. Hardware-specific implementations live in NIC-type files outside this wrapper; this file only enforces common validation and dispatch.

## Risks
The wrappers assume NIC-type callbacks handle VF index bounds and hardware policy. VLAN protocol support is intentionally narrow; callers requesting 802.1ad or other protocols get `-EPROTONOSUPPORT`.

## Test/build signals
Build signal is matching declarations in `sriov.h` under `CONFIG_SFC_SRIOV`. Runtime signals are netlink VF configuration return values and whether underlying NIC-type callback members are populated.
