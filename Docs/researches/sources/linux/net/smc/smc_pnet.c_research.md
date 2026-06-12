# Research: sources/linux/net/smc/smc_pnet.c

## Purpose

`smc_pnet.c` implements SMC physical network ID management. It provides the generic netlink API for configuring PNET table entries, tracks PNET IDs attached to network devices, reacts to netdevice lifetime events, and resolves SMC-R RoCE or SMC-D ISM devices that belong to the same physical network as the TCP handshake path.

## Important APIs and Data Structures

- `struct smc_pnetentry` stores one user configured PNET mapping, either Ethernet interface name plus `net_device` reference or IB/SMCD device name plus port.
- `smc_pnet_policy`, `smc_pnet_ops`, and `smc_pnet_nl_family` define the `SMC_PNETID_*` generic netlink interface for get, add, delete, dump, and flush.
- `smc_pnet_is_pnetid_set()`, `smc_pnet_match()`, and `smc_pnetid_valid()` validate and compare the fixed-width SMC PNET identifiers.
- `smc_pnet_find_roce_resource()`, `smc_pnet_find_ism_resource()`, and `smc_pnet_find_alt_roce()` are runtime lookup APIs used during SMC connection setup and link failover.
- `smc_pnet_net_init()`, `smc_pnet_net_exit()`, `smc_pnet_init()`, and `smc_pnet_exit()` wire table state into network namespaces and global notifier/netlink registration.

## Control Flow

Administrative add requests enter through `smc_pnet_add()` and `smc_pnet_enter()`. The code normalizes the PNET ID, optionally adds an Ethernet mapping in the request namespace, and, only in `init_net`, applies or records IB/SMCD mappings. Existing hardware-defined PNET IDs block user table insertion so user configuration does not override device-provided identity.

Delete and flush paths use `smc_pnet_remove_by_pnetid()`, which removes matching table entries and releases held netdevice references. In `init_net`, it also clears matching user-provided PNET IDs from known SMC-R and SMC-D devices.

Runtime lookup starts from a socket destination route in `smc_pnet_find_roce_resource()` or `smc_pnet_find_ism_resource()`. The selected network device is reduced to a base lower device, then the code tries hardware PNET ID, table PNET ID for the base device, and table PNET ID for the stacked device. SMC-R then searches active RDMA ports in the same net namespace and validates GID/VLAN data; SMC-D searches ISM devices that match and can talk to the peer.

Netdevice notifier events keep table-held `net_device` pointers and the per-net list of active netdevice PNET IDs synchronized across register, unregister, up, and down transitions.

## Dependencies

This file depends on generic netlink, net namespaces, rtnl-protected netdevice stacking APIs, device reference tracking, RDMA verbs namespace checks, SMC IB/ISM device registries, SMC core link-group state, and optional architecture PNET ID support through `smc_pnetid_by_dev_port()`.

## Integration Points

The generic netlink family exposes SMC PNET administration to userspace. Connection setup uses the lookup APIs to choose RoCE or ISM resources that share the handshake network's PNET ID. Device registration code calls `smc_pnetid_by_table_ib()` and `smc_pnetid_by_table_smcd()` to apply stored user mappings when devices appear. Netdevice events notify both this table and SMC IB code.

## Risks

The main risks are device lifetime and namespace mistakes. Ethernet mappings hold netdevice references and must release them on unregister, delete, and netns teardown. IB and SMCD PNET entries are restricted to `init_net`, while Ethernet entries are per namespace; changing that split can expose devices to the wrong namespace. Resource selection relies on fallback ordering between hardware IDs, table IDs, and direct RDMA netdev matching. Locking spans pnet table mutexes, RDMA/ISM device-list mutexes, rtnl, and per-net rwlocks, so reordering can create deadlocks or stale lookups.

## Test and Build Signals

Build coverage should include `CONFIG_SMC`, RDMA support, SMC-D support, and both enabled and disabled `CONFIG_HAVE_PNETID`. Runtime signals include successful `SMC_PNETID_ADD/DEL/GET/FLUSH`, stable netdevice up/down/register/unregister cycles, correct behavior in non-initial net namespaces, no netdevice reference leaks, and successful SMC-R/SMC-D connection setup with matching and non-matching PNET IDs.
