# Research: sources/linux/drivers/net/netdevsim/ipsec.c

## Purpose
This file implements netdevsim XFRM/IPsec hardware offload simulation. It accepts ESP/AH crypto offload SAs, stores minimal key, salt, address, and direction state, validates transmit packets against the stored SA table, and exposes a debugfs view of configured SAs.

## Important APIs/Data Structures
The public entry points are `nsim_ipsec_init`, `nsim_ipsec_teardown`, and `nsim_ipsec_tx`. `struct nsim_ipsec` contains the fixed SA array, SA count, TX counter, and debugfs file. `struct nsim_sa` stores the backing `xfrm_state`, destination address, AES key words, salt, `used`, `crypt`, and `rx` flags. `nsim_xfrmdev_ops` wires `nsim_ipsec_add_sa` and `nsim_ipsec_del_sa` into XFRM.

## Control Flow
Initialization installs `xfrmdev_ops`, enables ESP-related netdev features, and creates the `ipsec` debugfs file. Adding an SA validates protocol, rejects compression, requires crypto offload, checks AEAD algorithm `rfc4106(gcm(aes))`, enforces 128-bit ICV and 128-bit key plus optional salt, stores the first free SA slot, and writes an encoded `offload_handle`. Deleting clears that slot. TX validation checks for a secpath, finds the input XFRM state, decodes the handle, validates bounds and protocol, and increments the simulator TX counter.

## Dependencies
The file depends on XFRM device offload APIs, AEAD XFRM state fields, ESP/AH protocol constants, netdev feature flags, debugfs, skbuff security paths, and netlink extack reporting.

## Integration Points
`netdev.c` calls `nsim_ipsec_init` when registering PF devices and calls `nsim_ipsec_tx` from `ndo_start_xmit`. XFRM userspace tools exercise the add/delete callbacks through normal IPsec state configuration. The debugfs file reports current offload state for tests.

## Risks
The SA table is fixed at 33 entries and returns `-ENOSPC` when full. The code keeps raw `xfrm_state *` pointers and assumes XFRM lifetime rules protect them while installed. `offload_handle` uses a high-bit validity marker because index zero is not accepted by XFRM. TX path failures drop packets, so validation regressions surface as data loss rather than setup errors.

## Test/Build Signals
Build coverage requires `CONFIG_XFRM_OFFLOAD`; otherwise header stubs bypass this file. Tests should add and delete inbound/outbound ESP SAs, reject unsupported algorithms and compression, fill the SA table, inspect debugfs output, transmit packets with valid and invalid handles, and tear down with no remaining SAs.
