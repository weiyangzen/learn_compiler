# Research: sources/linux/drivers/net/wireless/marvell/libertas/dev.h

## Purpose
This header defines Libertas device-private state. It collects all per-card networking, cfg80211, mesh, debugfs, power-management, hardware access, firmware, command, event, TX, locking, radio, scan, and firmware-loading fields into `struct lbs_private`.

## Important APIs/Data Structures
`struct sleep_params` stores firmware sleep tuning fields. `struct lbs_mesh_stats` stores mesh forwarding/drop counters when mesh support is enabled. `struct lbs_private` is the core runtime object shared by common code and bus transports.

Important `lbs_private` fields include netdev and wireless_dev pointers, scan request state, mesh netdev/stats, debugfs dentries, power-save and deep/host sleep flags and wait queues, bus callback hooks such as `hw_host_to_card`, card capability and EEPROM-derived data, command queues and response buffers, event FIFO, main/work threads, WEP and WOL state, TX pending buffers, locks, radio/channel/power settings, delayed scan work, and firmware load table/callback state. The inline `lbs_iface_active` checks whether the main or mesh interface is running.

## Control Flow
There is no major runtime flow in the header aside from `lbs_iface_active`. The struct layout supports control flows implemented elsewhere: card setup fills hardware callbacks and firmware data, command code manipulates command queues, cfg80211 code manipulates scan and connection fields, debugfs stores dentries, and bus code updates firmware readiness and surprise removal.

## Dependencies
The header includes `defs.h`, `decl.h`, `host.h`, and kfifo support. It depends on kernel netdevice, workqueue, timer, wait queue, mutex, spinlock, firmware, and cfg80211 types through those includes and users.

## Integration Points
Every major Libertas subsystem accepts `struct lbs_private *`. Bus drivers set transport callbacks and card pointers, main lifecycle allocates and initializes the structure, command code uses queues and buffers, cfg80211 uses connection/scan state, debugfs uses dentries and register offsets, and firmware loading stores table iteration state here.

## Risks
Because the struct is a shared mutable hub, locking discipline is essential. `driver_lock` protects command/event/TX fields in some paths, `lock` serializes higher-level command response processing, and netdev serialization protects other TX fields. Adding fields without clear ownership can introduce races. Conditional mesh fields require guards or helper stubs.

## Test/Build Signals
Build all Libertas variants with and without mesh. Runtime validation should exercise card add/remove, interface start/stop, command queue lifecycle, scan work cancellation, host/deep sleep wait queues, WOL settings, firmware async loading, and `lbs_iface_active` with main and mesh interfaces.
