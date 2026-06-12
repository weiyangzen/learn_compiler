# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_switchdev.c

## Purpose
`icssm_switchdev.c` connects ICSSM switch-mode hardware offload to Linux switchdev. It handles STP state attributes, static FDB add/delete events, MDB host multicast object updates, and registration of switchdev notifier blocks.

## Important APIs/Data Structures
- `struct icssm_sw_event_work` carries deferred switchdev FDB events with copied FDB info and netdevice reference tracking.
- `icssm_prueth_sw_set_stp_state()` and `icssm_prueth_sw_get_stp_state()` read/write firmware STP bytes in `struct fdb_tbl`.
- `icssm_prueth_sw_attr_set()` handles `SWITCHDEV_ATTR_ID_PORT_STP_STATE`.
- `icssm_prueth_sw_switchdev_event()` handles atomic switchdev notifications and defers FDB work.
- `icssm_prueth_sw_blocking_event()` handles blocking object and attribute notifications.
- `icssm_prueth_sw_register_notifiers()` and `icssm_prueth_sw_unregister_notifiers()` manage notifier registration.

## Control Flow
For STP attributes, switchdev dispatch calls `icssm_prueth_sw_attr_set`, which ignores events while the interface/FDB is down, writes the new STP state, and queues an FDB purge if the state changed. For FDB add/delete notifications, the atomic notifier checks that the netdev is an ICSSM offload port, allocates work, copies the FDB info and MAC address, holds the netdev, and queues work. The worker runs under RTNL, skips if the FDB table is unavailable, adds only user-added non-local entries, marks added entries offloaded, and deletes non-local entries.

MDB add/delete events arrive through the blocking notifier. Add computes the ICSSM multicast hash and allows that bin. Delete recomputes the hash and only disallows the bin if no remaining bridge multicast address hashes to the same bin.

## Dependencies
Depends on Linux switchdev, netdevice reference tracking, RTNL locking, and Ethernet helpers. It uses ICSSM core state from `icssm_prueth.h`, FDB operations from `icssm_prueth_switch.h`, FDB layout from `icssm_prueth_fdb_tbl.h`, and multicast hash/bin helpers from the core file.

## Integration Points
Registered from `icssm_prueth_register_notifiers()` and unregistered during driver remove. It integrates Linux bridge/switchdev events with firmware-visible FDB/STP/multicast filter state. It reports successful static FDB adds back to switchdev with `SWITCHDEV_FDB_OFFLOADED`.

## Risks
The atomic notifier path must duplicate FDB info correctly before deferring work; failure paths must release allocated memory and netdev references. STP updates silently no-op while the interface is down because `fdb_tbl` is absent, so bridge state must be reapplied or initialized on open by other paths. MDB filtering is hash-bin based, so different multicast addresses can collide; delete logic checks bridge MC addresses but cannot distinguish every possible source of bin occupancy. The code assumes `netdev_priv(ndev)` is safe after `icssm_prueth_sw_port_dev_check`.

## Test/Build Signals
Build needs switchdev APIs and the ICSSM switch interface. Runtime validation should cover bridge STP transitions, static FDB add/delete offload reporting, local FDB suppression, deferred work during device down/up races, MDB add/delete with hash collisions, notifier registration failure unwinding, and module/remove unregister paths.
