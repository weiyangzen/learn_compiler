# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_fdb.c

## Purpose
This file handles switchdev FDB notifications for LAN966x and bridges them into hardware MAC table programming and CPU-copy state for bridge master entries.

## Important APIs/Data Structures
`struct lan966x_fdb_entry` stores bridge-master FDB MAC/VLAN entries with reference counts. `struct lan966x_fdb_event_work` snapshots switchdev notification data for ordered workqueue processing. Exported functions initialize/deinitialize the FDB workqueue, flush it, write/erase stored entries for a VLAN, and handle switchdev FDB events.

## Control Flow
`lan966x_handle_fdb` filters add/delete events, copies notifier data in atomic context, and queues ordered work. Worker dispatch depends on `orig_dev`: port events program user-added locked MAC entries, bridge master events maintain the stored CPU-copy FDB list and program CPU entries only when the CPU is a member of the VLAN, and LAG master events are handled only by the first LAN966x member port.

## Dependencies
It depends on switchdev notifier structures, LAN966x netdev detection, MAC table helpers, VLAN CPU membership helpers, and LAG first-port logic declared in `lan966x_main.h`.

## Integration Points
Switchdev notifier code calls `lan966x_handle_fdb`. VLAN code can call `lan966x_fdb_write_entries` and `lan966x_fdb_erase_entries` when CPU VLAN membership changes. MAC programming is delegated to `lan966x_mac_add_entry`, `lan966x_mac_del_entry`, `lan966x_mac_cpu_learn`, and `lan966x_mac_cpu_forget`.

## Risks
Notifier data must be deep-copied because work runs asynchronously; allocation failures drop events. Reference counting for bridge FDB entries must remain balanced across duplicate VLAN/MAC adds and deletes. LAG FDB offload relies on first-port selection to avoid duplicate hardware programming.

## Test/Build Signals
Runtime signals include bridge FDB add/delete offload notifications, `bridge fdb show` offloaded flags, correct behavior when VLAN CPU membership changes, and no workqueue use-after-free during teardown after `lan966x_fdb_flush_workqueue`/deinit.
