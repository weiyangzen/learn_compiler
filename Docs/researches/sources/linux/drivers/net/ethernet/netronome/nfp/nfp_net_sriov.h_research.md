# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.h

## Purpose
Defines the firmware ABI layout for PF-to-firmware SR-IOV VF configuration and declares the NFP VF netdev callback helpers.

## Important APIs/Data Structures
- `NFP_NET_VF_CFG_MB_*` macros define the mailbox header: capability bits, return code, update mask, and target VF number.
- `NFP_NET_VF_CFG_*` macros define each VF entry: MAC, control flags, VLAN tag/protocol/QoS/VID, and min/max rate.
- Capability bits cover MAC, VLAN, spoof check, link state, trust, VLAN protocol, and rate control.
- Update bits mirror settable properties for firmware reconfiguration.
- Declares all `nfp_app_set_vf_*()` setters and `nfp_app_get_vf_config()`.

## Control Flow
This header supplies layout constants only. `nfp_net_sriov.c` uses them to validate capability bits, write per-VF entries after the mailbox header, set update masks, and decode state into netlink VF info.

## Dependencies
Requires kernel network types such as `struct net_device`, `__be16`, and `struct ifla_vf_info` from includers.

## Integration Points
PF probe maps the backing table as `pf->vfcfg_tbl2`; SR-IOV setters use this ABI to communicate with firmware. Representor and PF netdev ops expose the declared functions to user-space netlink commands.

## Risks
The comments note that `MAC_LO` placement enables a single six-byte NFP read. Any layout change breaks firmware compatibility. Rate uses `0xffff` as a special maximum/sentinel value, so callers must preserve the encoding.

## Test/Build Signals
Build signals include successful compilation of SR-IOV callbacks. Runtime signals include firmware capability detection, correct mailbox return-code handling, and VF configuration round trips matching the values written by netlink.
