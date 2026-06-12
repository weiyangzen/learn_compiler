# Research: sources/linux/drivers/misc/sgi-xp/xpc_main.c

## Purpose

This file is the common XPC module lifecycle and orchestration layer. It initializes architecture operations, sysctls, reserved pages, heartbeat/discovery threads, per-partition channel managers, channel kthreads, reboot/die notifiers, and orderly module/system teardown.

## Important APIs/Data Structures

- `xpc_arch_ops` is the global architecture operation table consumed throughout XPC.
- Module parameters/sysctls include heartbeat interval, heartbeat check interval, disengage time limit, and kdebug ignore.
- Heartbeat/discovery state includes `xpc_activate_IRQ_rcvd`, `xpc_activate_IRQ_wq`, `xpc_hb_timer`, `xpc_hb_checker_exited`, and `xpc_discovery_exited`.
- Kthread helpers include `xpc_channel_mgr()`, `xpc_activate_partition()`, `xpc_activate_kthreads()`, `xpc_create_kthreads()`, and `xpc_kthread_start()`.
- Lifecycle functions include `xpc_init()`, `xpc_do_exit()`, `xpc_exit()`, reboot notifier, and die notifier handlers.

## Control Flow

Module init selects UV support, sets up partition structures, registers sysctls, initializes the local reserved page, registers reboot/die notifiers, starts the heartbeat checker and discovery threads, then installs XPC functions into XP via `xpc_set_interface()`.

The heartbeat checker starts the heartbeat timer, periodically validates remote heartbeats, and processes activation IRQs. Discovery scans machine regions for remote reserved pages. Activating a partition sets up channel structures, allows heartbeat, makes first contact, marks the partition active, and then runs the channel manager until deactivation.

Channel kthreads perform connected callouts, deliver pending payloads, sleep as idle workers, send disconnecting callouts, and update engagement counts on exit. Teardown stops discovery/heartbeat, deactivates partitions, waits for disengagement, clears the XP interface, unregisters sysctls/notifiers, tears down partitions, and exits UV support.

## Dependencies

The file depends on Linux module, kthread, timer, sysctl, reboot, kdebug, delay, and slab APIs plus `xpc.h`. On x86_64 it checks trap numbers through `<asm/traps.h>`. UV-specific initialization and all hardware actions are delegated through `xpc_init_uv()` and `xpc_arch_ops`.

## Integration Points

XP clients see this file through the interface installed by `xpc_set_interface()`. `xpc_partition.c` provides reserved-page discovery and deactivation helpers called here. `xpc_channel.c` provides channel processing and send/receive entry points. Platform code supplies heartbeat, activation IRQ, chctl, message queue, and engagement operations.

## Risks

Exit ordering is high risk: XPC must prevent new XP calls, stop background threads, deactivate remote partitions, and wait for references before freeing shared structures. The die notifier runs in failure contexts and uses polling/udelay rather than normal sleep paths. Kthread creation failure can force channel disconnects or module init failure. Tunable heartbeat intervals affect false partition-down detection and deactivation latency.

## Test/Build Signals

Build signals include successful registration of module init/exit, sysctl tables, notifiers, and kthread functions. Runtime signals include heartbeat increments, discovery thread completion, active partition channel managers, successful `xpc_set_interface()` installation, clean `xpc_do_exit()` logs that all partitions deactivated, and module parameters visible through sysctl/module parameter interfaces.
