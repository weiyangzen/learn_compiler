# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.c

## Purpose
Implements PF-side SR-IOV VF configuration netdev callbacks. It writes VF MAC, VLAN, rate, spoof-check, trust, and link-state settings into firmware-visible VF configuration memory, signals firmware reconfiguration, and reads VF configuration back into `ifla_vf_info`.

## Important APIs/Data Structures
- Public callbacks are `nfp_app_set_vf_mac()`, `nfp_app_set_vf_vlan()`, `nfp_app_set_vf_rate()`, `nfp_app_set_vf_spoofchk()`, `nfp_app_set_vf_trust()`, `nfp_app_set_vf_link_state()`, and `nfp_app_get_vf_config()`.
- `nfp_net_sriov_check()` validates app state, firmware capability bits, and VF index.
- `nfp_net_sriov_update()` writes the mailbox VF number/update mask and calls `nfp_net_reconfig(..., NFP_NET_CFG_UPDATE_VF)`.
- VF fields are packed with `FIELD_PREP()`/`FIELD_GET()` according to `nfp_net_sriov.h`.

## Control Flow
Each setter validates capability and arguments, computes the per-VF offset after the mailbox header, writes the relevant field, then requests a firmware update. The firmware return code is read from the mailbox and converted to a negative errno. The getter reads all supported fields and conditionally includes VLAN protocol and rate data only if firmware advertises those capabilities.

## Dependencies
Uses NFP app/PF state, `vfcfg_tbl2` mapped by PF probe, control update bit `NFP_NET_CFG_UPDATE_VF`, VF layout macros from `nfp_net_sriov.h`, and Linux netdev SR-IOV data types.

## Integration Points
Representor netdev ops expose these callbacks, and normal PF netdev paths can also route ndo VF operations to them through app helpers. Firmware consumes the VF config table and mailbox update masks.

## Risks
The table is shared with firmware, so offset/packing/endian mistakes directly misconfigure VFs. The MAC setter rejects multicast but permits firmware to reject other policy. VLAN protocol support is optional; older firmware only supports default C-tag behavior. The update function uses the first vNIC for reconfiguration signaling, so PF vNIC list integrity is required.

## Test/Build Signals
Build signals include matching SR-IOV macro declarations and `ifla_vf_info` fields. Runtime signals include `ip link set vf ...` commands returning expected errno values, firmware refusal warnings when appropriate, `ip link show` reporting configured VF state, and VF reload applying MAC changes as warned.
