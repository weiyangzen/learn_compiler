# Research: sources/linux/net/hsr/hsr_main.c

## Purpose
Implements module-level HSR/PRP event handling, netdevice notifier registration, device event reactions, and module init/exit.

## Important APIs/Data Structures
- `hsr_netdev_notify()` handles netdevice events for HSR masters and slave/interlink ports.
- `hsr_port_get_hsr()` finds a port by `enum hsr_port_type` under RTNL.
- `hsr_get_version()` returns the HSR/PRP protocol version and is exported.
- `hsr_nb` registers the netdevice notifier.

## Control Flow
Notifier handling resolves whether the event device is an HSR port or master. UP/DOWN/CHANGE recompute carrier and operstate. CHANGENAME renames debugfs for masters. CHANGEADDR on slave A propagates the new MAC to the master and, for PRP, slave B, then recreates the self node. CHANGEMTU on slaves constrains the master MTU to the maximum allowed by slaves. UNREGISTER of a slave deletes its port and removes the master if no slaves remain. PRE_TYPE_CHANGE rejects type changes for HSR devices.

Module init verifies HSR tag size, registers the netdevice notifier, then initializes HSR netlink. Exit tears down netlink, debugfs root, and notifier.

## Dependencies
- Device helpers from `hsr_device.c`.
- Node helpers from `hsr_framereg.c`.
- Slave and netlink helpers from files outside this work item.
- RTNL, netdevice notifier, RCU/list, timer, and Ethernet helpers.

## Integration Points
- Central event bridge between lower netdevices and HSR virtual devices.
- `hsr_netlink_init()`/`exit()` connects rtnetlink/generic-netlink control plane.
- Exported `hsr_get_version()` allows other kernel code to query protocol version.

## Risks
- Notifier event comments for NETDEV_UP/DOWN appear inverted in wording; behavior relies on event constants, not comments.
- CHANGEADDR assumes a slave B port may exist and uses master/self-node updates to avoid accepting looped self frames.
- Unregister path can delete the master device when all slaves are gone; ordering must remain under RTNL.

## Test/Build Signals
- `BUILD_BUG_ON(sizeof(struct hsr_tag) != HSR_HLEN)` catches packet layout drift.
- Module load succeeds only if notifier and netlink registration both succeed.
- No file-local unit tests are present.
