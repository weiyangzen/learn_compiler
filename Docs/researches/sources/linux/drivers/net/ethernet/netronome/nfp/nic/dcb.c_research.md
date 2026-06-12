# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nic/dcb.c

## Purpose
This file implements DCB/DCBNL support for the NFP NIC app. It maps firmware DCB configuration memory, exposes IEEE ETS/maxrate/DSCP app operations, and sends mailbox updates to firmware.

## Important APIs/Data Structures
It uses `struct nfp_dcb` from `nic/main.h`. Public APIs are `nfp_nic_dcb_init()` and `nfp_nic_dcb_clean()`. Internal DCBNL callbacks include ETS get/set, maxrate get/set, app set/delete, and helpers for trust mode, TC-to-index mapping, rate fill, and firmware table updates.

## Control Flow
Init maps runtime symbol `net.dcbcfg_tbl`, initializes default PCP/TC/TSA/rate state, and installs `dcbnl_ops` when mapping succeeds. Set operations validate user input, write config bytes/words into the mapped firmware table, lock the NFP net mailbox, set an update mask, and trigger `NFP_NET_CFG_MBOX_CMD_DCB_UPDATE`.

## Dependencies
It depends on netdevice/DCBNL APIs, NFP app/net/PF structures, runtime symbol mapping through `nfp_pf_map_rtsym()`, CPP area release, and mailbox helpers from NFP net code.

## Integration Points
`nic/main.c` calls DCB init/clean per vNIC. Firmware consumes the mapped DCB table and mailbox update masks to apply QoS, DSCP, PCP, ETS, trust, and rate changes.

## Risks
The firmware table layout is hard-coded through offsets and masks. DSCP protocol values must stay within the 64-entry array expected by DCBNL callers. Mailbox locking/reconfig errors must abort state updates carefully to avoid driver/firmware divergence.

## Test/Build Signals
Build requires `CONFIG_DCB` for this file to be active. Runtime signals include failure to map `dcbcfg_tbl`, validation warnings for bad ETS percentages or rates, mailbox errors, and visible DCBNL operations on the netdev.
