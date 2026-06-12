# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_bond.c

## Purpose
This file implements HNS RoCE support for Ethernet bonding/LAG. It tracks eligible netdevice bond groups per PCI bus, reacts to netdevice notifier events, initializes/uninitializes RoCE clients for slave functions, and sends bond state commands to hardware.

## Important APIs/Data Structures
- Static `roce_bond_xa` maps bus numbers to `struct hns_roce_die_info`.
- `hns_roce_get_bond_grp()` locates an existing bond group for a netdev and bus.
- `hns_roce_alloc_bond_grp()` allocates two possible bond groups per bus, assigns bond IDs, initializes delayed work, and registers netdevice notifiers.
- `hns_roce_dealloc_bond_grp()` unregisters notifiers and frees all groups.
- `hns_roce_cleanup_bond()`, `hns_roce_bond_init()`, `hns_roce_bond_suspend()`, and `hns_roce_bond_resume()` provide lifecycle hooks.
- The internal state machine uses `HNS_ROCE_BOND_NOT_ATTACHED`, `NOT_BONDED`, `IS_BONDED`, `SLAVE_CHANGE_NUM`, and `SLAVE_CHANGESTATE`.

## Control Flow
Netdevice `NETDEV_CHANGEUPPER` and `NETDEV_CHANGELOWERSTATE` events are filtered against LAG masters/ports and per-bus bond groups. Accepted events update bond metadata under `bond_mutex` and schedule delayed work. `hns_roce_bond_work()` revalidates slave support, refreshes `slave_map`, then either sets a new bond, changes active slave state, changes slave count, or clears unsupported bonds. Set/change/clear flows call HNS hardware bond commands and may switch the main RoCE device by uninitializing/reinitializing slave clients.

## Dependencies
The file depends on Linux bonding and LAG notifier APIs, RDMA netdev binding helpers, HNS3 `hnae3_handle`, HNS RoCE v2 client hooks, and HNS hardware bond commands. Within this subset it relies on `hns_roce_bond.h` definitions and central device helpers such as `get_hr_netdev()` and `get_hr_bus_num()`.

## Integration Points
Bonding integrates with RDMA device registration through `ib_device_set_netdev()` and RoCE GID rescan/removal. It also integrates with reset/suspend handling through `hns_roce_bond_init()`, `hns_roce_bond_suspend()`, and `hns_roce_bond_resume()`. Hardware state is driven through `hns_roce_cmd_bond()` with set, change, and clear command types.

## Risks
The code is concurrency-heavy: netdevice notifiers, delayed work, RCU netdev traversal, per-bond mutexes, and per-die suspend counters must remain ordered. `get_upper_dev_from_ndev()` assumes a master upper device exists before `dev_hold()`, so event filtering must prevent null upper access. State transitions that uninitialize and reinitialize RoCE clients can race with unregister/reset if notifier suspension is wrong. Unsupported slave combinations must clear existing bond state without leaving stale `net_dev` or handle pointers.

## Test/Build Signals
Build signals include availability of bonding, LAG, HNS3, and HNS v2 symbols. Runtime testing should cover active-backup and hash bonds, unsupported hash types, slave add/remove, link state changes, reset recovery, suspend/resume notifier behavior, and clean module removal with all delayed work cancelled.
