# Research: sources/linux/net/bridge/br_switchdev.c

## Purpose

`br_switchdev.c` connects the software bridge to switchdev hardware offload drivers. It offloads bridge port flags, VLANs, FDB entries, MDB entries, STP state-related forwarding hints, and replay of existing bridge objects when a port becomes offloaded. It also tracks switch hardware domains to avoid duplicate software forwarding when hardware has already forwarded within the same domain.

## Important APIs/Data Structures

Exported APIs include frame marking helpers (`br_switchdev_frame_uses_tx_fwd_offload()`, `br_switchdev_frame_set_offload_fwd_mark()`, `nbp_switchdev_frame_mark_tx_fwd_offload()`, `nbp_switchdev_frame_mark_tx_fwd_to_hwdom()`, `nbp_switchdev_frame_mark()`, `nbp_switchdev_allowed_egress()`), port flag offload (`br_switchdev_set_port_flag()`), FDB/MDB notify (`br_switchdev_fdb_notify()`, `br_switchdev_mdb_notify()`), VLAN add/delete (`br_switchdev_port_vlan_add()`, `br_switchdev_port_vlan_no_foreign_add()`, `br_switchdev_port_vlan_del()`), and port offload lifecycle (`br_switchdev_port_offload()`, `br_switchdev_port_unoffload()`, `br_switchdev_port_replay()`).

Important local state includes static key `br_switchdev_tx_fwd_offload`, per-port `hwdom`, `offload_count`, and physical parent ID (`ppid`). Local replay helpers convert bridge FDB, VLAN, and MDB state into switchdev notifier objects.

## Control Flow

On packet ingress/egress, frame marking records the source hardware domain and whether TX forwarding offload can be used. `nbp_switchdev_allowed_egress()` suppresses software forwarding to ports in hardware domains that already received the frame. Port flag changes first ask drivers whether the requested mask is supported, then send deferred `SWITCHDEV_ATTR_ID_PORT_BRIDGE_FLAGS` updates.

When a port is offloaded, `br_switchdev_port_offload()` obtains the device's physical parent ID, assigns or reuses a bridge hardware domain, increments offload counters, optionally enables TX forwarding offload, then replays existing VLAN, MDB, and FDB objects to the driver. Failure unwinds the offload registration. Unoffload replays deletions in reverse object order, processes deferred switchdev work, and releases the hardware-domain/offload state.

FDB notifications skip locked entries and certain user-added dynamic entries that drivers do not understand, then send add/delete notifiers. VLAN operations create `SWITCHDEV_OBJ_ID_PORT_VLAN` objects. MDB operations, under multicast snooping, queue multicast entries while holding the multicast lock, replay them outside the lock, and use completion callbacks to mark port-group offload success or failure.

## Dependencies

The file depends on switchdev core, rtnetlink assertions, netdevice physical parent IDs, skb bridge control block fields, multicast helpers, VLAN helpers, FDB structures, and `br_private.h`. MDB support depends on `CONFIG_BRIDGE_IGMP_SNOOPING`; frame/offload APIs depend on `CONFIG_NET_SWITCHDEV` through declarations and stubs in `br_private.h`.

## Integration Points

Bridge FDB, VLAN, MDB, forwarding, and port-flag paths call into this file whenever software state should be mirrored to hardware. Switchdev drivers call `br_switchdev_port_offload()` and `br_switchdev_port_unoffload()` when lower devices join or leave bridge offload. Netlink/sysfs port flag changes integrate through `br_switchdev_set_port_flag()`. Multicast offload completion can trigger MDB flag-change notifications if offload failure reporting is enabled.

## Risks

Replay ordering and error unwinding are critical: partial VLAN/MDB/FDB replay failures must not leave the port marked offloaded without synchronized objects. Hardware-domain tracking assumes equal physical parent IDs imply shared forwarding domains; wrong IDs can cause duplicate delivery or dropped software forwarding. Deferred switchdev events can race with replay, which is why MDB replay suppresses duplicates already queued. Locked FDB entries are intentionally not offloaded, so behavior differs for MAB/security features.

## Test/Build Signals

Build coverage should include switchdev enabled and disabled, multicast snooping enabled and disabled, and IPv6 multicast. Runtime tests should offload a bridge port, verify replay of preexisting VLAN/FDB/MDB state, add/delete objects after offload, change port flags, unoffload and confirm deletion replay, test TX forwarding offload across multiple hardware domains, and exercise offload driver `-EOPNOTSUPP` paths. Packet tests should confirm no duplicate forwarding within a hardware domain.

