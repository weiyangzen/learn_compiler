# Research: sources/linux/include/net/rtnetlink.h

## Purpose
This header defines kernel-side rtnetlink registration and link/address-family operation interfaces. It is the contract used by network subsystems and virtual-device drivers to register rtnetlink message handlers, link kinds, and per-address-family link attributes.

## Important APIs/data structures
- `rtnl_doit_func` and `rtnl_dumpit_func` type request and dump handlers for rtnetlink messages.
- `struct rtnl_msg_handler` binds owner, protocol, message type, callbacks, and `enum rtnl_link_flags`.
- `struct rtnl_newlink_params` bundles namespace and parsed attribute arrays for link creation.
- `struct rtnl_link_ops` describes a link kind, allocation/setup hooks, new/change/delete callbacks, dump/stat callbacks, queue-count callbacks, slave callbacks, and namespace/stat helpers.
- `struct rtnl_af_ops` lets address families validate, set, size, and dump `IFLA_AF_SPEC` and statistics data.
- Registration helpers include `rtnl_register_many`, `rtnl_link_register`, and `rtnl_af_register`; creation/configuration helpers include `rtnl_create_link`, `rtnl_delete_link`, and `rtnl_configure_link`.

## Control flow
Message dispatch is represented declaratively: handlers are registered as arrays, and `rtnl_msgtype_kind()` classifies new/delete/get/set messages from the low bits. New link operations flow through parsed attributes into `rtnl_newlink_params`, then into a driver's `newlink`/`changelink` callbacks. Namespace helpers pick `link_net`, `peer_net`, or fall back to `src_net`.

## Dependencies
The file depends on UAPI rtnetlink definitions, SRCU, and netlink types through `<linux/rtnetlink.h>`, `<linux/srcu.h>`, and `<net/netlink.h>`. It references `struct net`, `net_device`, `nlattr`, `sk_buff`, `nlmsghdr`, `module`, and `netlink_ext_ack`.

## Integration points
This is a central integration surface for virtual netdev drivers, AF-specific netdev configuration, module aliases via `MODULE_ALIAS_RTNL_LINK`, net namespace resolution, and netlink extended acknowledgements. SRCU/list fields in operation structs indicate registration is read concurrently by rtnetlink dispatch paths.

## Risks
Incorrect flags can change locking expectations for `doit` and dump callbacks. Drivers must keep attribute policies, maxtype values, namespace ownership, and queue counts consistent with netdev allocation. Callback implementations must populate dumps with sizes matching `get_size`/`get_xstats_size` to avoid malformed netlink messages.

## Test/build signals
Compile coverage should include drivers registering `rtnl_link_ops` and `rtnl_af_ops`. Runtime signals are `ip link add/change/delete` and link dump behavior, including namespace cases and extended ack error paths.
