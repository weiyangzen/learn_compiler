# Research: sources/linux/net/core/net-sysfs.h

## Purpose

`net-sysfs.h` is the local interface between the networking core and `net-sysfs.c`. It declares the lifecycle hooks that register/unregister a `struct net_device` with the device model, maintain per-queue kobjects, and adjust sysfs ownership when a device moves between network namespaces.

## Important APIs/Data Structures

- `netdev_kobject_init()` registers the networking device class and network namespace kobject namespace operations during boot.
- `netdev_register_kobject()` and `netdev_unregister_kobject()` create and remove the `struct device`/sysfs representation embedded in a `struct net_device`.
- `net_rx_queue_update_kobjects()` maintains sysfs kobjects for receive queues.
- `netdev_queue_update_kobjects()` maintains sysfs kobjects for transmit queues.
- `netdev_change_owner()` updates sysfs ownership after network namespace migration.
- `rps_default_mask_mutex` serializes access to the per-network-namespace default RPS CPU mask used by receive queue sysfs setup.
- `skb_defer_disable_key` is a static key declaration shared with networking code that conditionally controls deferred skb behavior.

## Control Flow

This header does not implement control flow directly. Its declarations are called from netdevice registration, queue-count update, namespace migration, and boot initialization paths. Queue update callers pass old and new queue counts; the implementation adds kobjects for newly visible queues and removes kobjects for queues that disappeared.

## Dependencies

The declarations depend on `struct net_device`, `struct net`, `struct mutex`, and static key infrastructure being visible to includers. The concrete implementation in `net-sysfs.c` additionally depends on `CONFIG_SYSFS`, RPS/XPS/BQL feature switches, the device model, and network namespace ownership helpers.

## Integration Points

The header is included by networking core code that needs to expose devices in `/sys/class/net`, by queue-management paths that resize RX/TX queue sysfs directories, and by namespace movement code that must map sysfs file ownership to the target user namespace. It is intentionally local to `net/core`, not a uapi surface.

## Risks

Because the header exposes registration and queue-kobject operations, callers must respect device lifetime and locking rules enforced by `net-sysfs.c`. Misordered calls can leave stale sysfs queue directories, leak kobject references, or publish attributes for devices that are unregistering. Ownership changes also depend on correct old/new namespace arguments.

## Test/Build Signals

Build coverage comes from compiling net core with sysfs-enabled and sysfs-disabled configurations. Runtime signals include successful creation/removal of `/sys/class/net/<ifname>`, queue directories under `queues/`, and correct uid/gid changes when devices move across namespaces with different owning user namespaces.
