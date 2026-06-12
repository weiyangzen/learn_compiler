# Research: sources/linux/net/bridge/br_stp_if.c

## Purpose

`br_stp_if.c` provides the interface-management side of bridge STP. It initializes port STP state, enables and disables STP behavior as bridges and ports come up or down, chooses kernel versus userspace STP, recalculates bridge IDs, and applies bridge/port priority and path-cost changes.

## Important APIs/Data Structures

Exported functions include `br_init_port()`, `br_stp_enable_bridge()`, `br_stp_disable_bridge()`, `br_stp_enable_port()`, `br_stp_disable_port()`, `br_stp_set_enabled()`, `br_stp_change_bridge_id()`, `br_stp_recalculate_bridge_id()`, `br_stp_set_bridge_priority()`, `br_stp_set_port_priority()`, `br_stp_set_path_cost()`, and `br_show_bridge_id()`.

The file uses `br_make_port_id()` to combine priority and port number, `BR_MAX_PORT_PRIORITY` to validate user input, `/sbin/bridge-stp` via `BR_STP_PROG`, and bridge fields such as `stp_mode`, `stp_enabled`, `stp_helper_active`, `bridge_id`, and per-port designated fields.

## Control Flow

Port initialization computes `p->port_id`, marks the port designated, moves it to blocking state, clears STP flags, and attempts to offload the bridge ageing time to the port device. Enabling a bridge starts the hello timer when kernel STP is active, schedules FDB garbage collection, emits config BPDUs, and enables eligible up ports. Disabling a bridge disables all active ports, clears topology-change state, then synchronously deletes bridge timers and cancels GC work.

`br_stp_set_enabled()` rejects STP if MRP is enabled, then starts or stops STP. Start logic optionally invokes `/sbin/bridge-stp start` in auto mode for the initial net namespace. If the userspace helper succeeds or user mode is selected, the bridge enters userspace STP; otherwise it falls back to kernel STP, clamps forward delay into protocol bounds, starts timers if needed, and recomputes port states. Stop logic invokes the userspace helper stop path when active and returns the bridge to `BR_NO_STP`.

Bridge ID changes update FDB local address state, bridge device address, designated root/bridge addresses on ports that referenced the old address, and recompute configuration. Recalculation chooses the lowest attached port MAC unless userspace explicitly set the bridge MAC. Priority and path-cost setters update STP fields and then rerun configuration and port-state selection.

## Dependencies

This file depends on kernel module-helper execution, rtnetlink assertions, Ethernet helpers, switchdev ageing-time offload through `__set_ageing_time()`, FDB helpers, multicast disable, STP core functions from `br_stp.c`, and declarations in `br_private.h` and `br_private_stp.h`.

## Integration Points

Bridge device open/close and port carrier changes call the enable/disable functions. Netlink and sysfs call `br_stp_set_enabled()`, priority setters, path-cost setters, and bridge ID formatting. Userspace STP integrates through `/sbin/bridge-stp` in auto or user mode. MRP integration is explicit: STP cannot be enabled if MRP already owns redundancy control.

## Risks

The kernel/userspace STP fallback path depends on usermode helper return codes and initial net namespace restrictions. Incorrect bridge ID recalculation can change the bridge MAC and disturb FDB/local entries. Port disable deletes learned FDB entries unless a backup port exists; this affects traffic recovery semantics. STP enable/disable mixes RTNL-level operations with `br->lock` and synchronous timer deletion, so ordering matters.

## Test/Build Signals

Runtime tests should cover enabling/disabling STP through netlink and sysfs, auto mode with helper present and absent, user mode, bridge priority changes, port priority/path-cost changes, bridge MAC changes, port add/remove/up/down, and STP rejection while MRP is enabled. Useful signals include `bridge link show` state updates, sysfs bridge ID output, FDB behavior after port disable, and timer cancellation on bridge shutdown.

