# Research: sources/linux/drivers/connector/connector.c

## Purpose
This file is the generic connector core. It creates the NETLINK_CONNECTOR socket, manages callback registration, routes incoming connector messages to matching callbacks, and sends connector messages to userspace via unicast or multicast.

## Important APIs/data structures
- `static struct cn_dev cdev` is the singleton connector-core device state.
- `cn_netlink_send_mult()` is the main outbound transport helper; `cn_netlink_send()` is its convenience wrapper.
- `cn_call_callback()` validates inbound payload size, finds the matching callback entry, and invokes the registered callback.
- Netlink socket hooks: `cn_bind()`, `cn_release()`, `cn_rx_skb()`.
- Callback registry exports: `cn_add_callback()` and `cn_del_callback()`.
- Init/teardown: `cn_init()` and `cn_fini()`.

## Control flow
`cn_init()` creates the connector netlink socket, allocates the callback queue device via `cn_queue_alloc_dev()`, marks the subsystem initialized, and creates `/proc/net/connector`. Incoming netlink messages arrive in `cn_rx_skb()`, which validates the message length and then passes a cloned skb into `cn_call_callback()`. `cn_call_callback()` looks up the callback by `msg->id`, takes a callback reference, invokes the callback, frees the skb, and releases the callback reference. Outbound producers call `cn_netlink_send_mult()` or `cn_netlink_send()`, which either use an explicit port/group or look up the group from the callback registry, package the payload into a new netlink skb, and broadcast/unicast it.

## Dependencies
- Netlink core (`netlink_kernel_create`, `netlink_broadcast_filtered`, `netlink_unicast`, socket callbacks).
- Connector queue backend from `cn_queue.c`.
- Procfs for `/proc/net/connector`.
- Capability and namespace checks via `ns_capable()` in the bind hook.

## Integration points
- Exports GPL symbols consumed by connector clients such as `cn_proc.c`.
- Creates the system-wide NETLINK_CONNECTOR family endpoint.
- Uses `/proc/net/connector` to expose registered callback IDs and names.
- Special-cases the `CN_IDX_PROC` multicast group in `cn_bind()` and `cn_release()` to allow non-root access and free per-socket proc state.

## Risks
- The core is a singleton; any bug in callback registration or teardown affects every connector client.
- Group lookup for outbound messages depends on the callback list if neither `portid` nor `__group` is provided. Missing callback registration therefore turns sends into `-ENODEV`.
- Inbound callback execution happens directly from the receive path after lookup, so long-running callbacks can delay connector message handling.

## Test/build signals
- Build signals: the file is one half of the `cn.o` composite and exports core connector symbols.
- Runtime positive signals: `cn_init()` successfully creates the netlink socket, queue device, and proc entry.
- Runtime failure signals: init returns errors on netlink or queue allocation failure; sends can return `-ENODEV`, `-ESRCH`, `-ENOMEM`, or `-EMSGSIZE` depending on routing/allocation state.
