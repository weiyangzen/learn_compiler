# Research: sources/linux/include/linux/connector.h

## Purpose
Declares the in-kernel connector interface, a small netlink-based event and command transport for registered kernel users identified by connector IDs.

## Important APIs/Data Structures
`struct cn_queue_dev` tracks callback queues, netlink socket state, and locking. `struct cn_callback_id` combines a symbolic name with a `struct cb_id`. `struct cn_callback_entry` stores callback list linkage, refcounting, associated queue, ID, callback function, sequence, and group. `struct cn_dev` describes the connector device. Public APIs include `cn_add_callback()`, `cn_del_callback()`, `cn_netlink_send_mult()`, `cn_netlink_send()`, queue callback management, queue allocation/free, and `cn_cb_equal()`.

## Control Flow
Kernel users register a callback for a connector ID. Incoming netlink messages are dispatched to matching callback entries. Outgoing messages are sent to a specific port, a group, or a group discovered from the message ID. Queue/device helpers manage callback lifetime around refcounts and list membership.

## Dependencies
This header depends on refcounts, lists, workqueues, netlink sockets, `struct sock`, `struct netlink_skb_parms`, `gfp_t`, and UAPI connector message and ID definitions.

## Integration Points
Connector users include kernel services that need simple netlink notifications or control paths. The UAPI header defines the wire format shared with userspace, while this header defines kernel registration and delivery hooks.

## Risks
Connector IDs must be unique and legally registered for in-kernel users. Send paths may silently fail under strong memory pressure and return `-ESRCH` when no listeners exist. Callback lifetime, refcounting, and queue locking are important because netlink traffic can race with callback removal.

## Test/Build Signals
Build connector users and netlink support together. Runtime validation should register/unregister callbacks, send multicast and port-directed messages, test no-listener behavior, and race userspace traffic against callback removal.
