# Research: sources/linux/include/linux/netlink.h

## Purpose
Declares core kernel netlink socket helpers, skb metadata, extended ACK reporting, multicast/unicast APIs, dump control, taps, and capability checks.

## Important APIs/Data Structures
`netlink_skb_parms` stores credentials, port ID, destination group, socket, namespace ID, and flags in `skb->cb`. `netlink_kernel_cfg` configures kernel netlink sockets. `netlink_ext_ack` carries diagnostic messages, bad/missing attributes, policy, and cookies. Macros set extack messages and attribute context. APIs cover kernel socket creation/release, group changes, acking, unicast/broadcast/filtering, notifier registration, skb attach/detach/send, dump callbacks/control, taps, namespace capability checks, and large skb allocation.

## Control Flow
Kernel subsystems create a netlink socket with callbacks, receive skbs with `NETLINK_CB` metadata, validate permissions/attributes, optionally populate extack, send replies or broadcasts, and use dump control for multipart table dumps.

## Dependencies
Depends on capability, skb, export, SCM credentials, UAPI netlink structures, modules, net namespaces, and generic netlink attribute policy types.

## Integration Points
Used broadly by kernel subsystems, including nfnetlink in this work item. Extack macros integrate validation code with userspace diagnostics and tracepoints.

## Risks
`skb->cb` space is limited and overlaid, so metadata use must fit `NETLINK_CTX_SIZE`. Formatted extack messages truncate at `NETLINK_MAX_FMTMSG_LEN`. Capability checks must use the right user namespace. Large skb cloning has special destructor handling for vmalloc heads.

## Test/Build Signals
Core build coverage is broad. Tests should cover kernel socket create/release, extack strings and bad attrs, multicast listener behavior, dumps with typed callback context, strict checking, capability denial, and large message allocation.
