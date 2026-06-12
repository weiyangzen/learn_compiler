# Research: sources/linux/net/ieee802154/netlink.c

## Purpose

`netlink.c` implements the older IEEE 802.15.4 generic netlink family. It provides common skb creation/reply/multicast helpers and registers command handlers for PHY, interface, MAC management, and LLSEC operations.

## Important APIs and Data Structures

- Message helpers are `ieee802154_nl_create()`, `ieee802154_nl_mcast()`, `ieee802154_nl_new_reply()`, and `ieee802154_nl_reply()`.
- Command table `ieee802154_ops` maps UAPI commands to `nl-phy.c` and `nl-mac.c` handlers.
- Multicast groups are `ieee802154_mcgrps`, indexed by coordinator and beacon group IDs.
- Generic netlink family is `nl802154_family`.
- Lifecycle APIs are `ieee802154_nl_init()` and `ieee802154_nl_exit()`.

## Control Flow

Outgoing unsolicited messages are allocated with a sequence number protected by `ieee802154_seq_lock`, finalized with `genlmsg_end()`, and multicast through the registered family. Replies allocate a netlink skb, add a reply header with `genlmsg_put_reply()`, and finish through `genlmsg_reply()`. Initialization registers the generic netlink family with all small ops and multicast groups; exit unregisters it.

## Dependencies

The file depends on generic netlink, netlink allocation, UAPI `linux/nl802154.h`, the local `ieee802154.h` declarations, and `ieee802154_policy` from `nl_policy.c`.

## Integration Points

`core.c` calls `ieee802154_nl_init()` and `ieee802154_nl_exit()`. `nl-phy.c` implements PHY/interface handlers referenced by the op table. `nl-mac.c` implements MAC management and LLSEC handlers. Userspace sees the family name and multicast groups from the UAPI constants.

## Risks

The helper uses `GFP_ATOMIC` for request-to-userspace messages, so allocation failures must be handled by callers. The op table mixes simple `.doit` handlers and dump handlers; handler prototypes must stay synchronized with the macros in `ieee802154.h`. This older family coexists with the newer `nl802154.c` family, which can confuse naming and policy changes.

## Test and Build Signals

Build signals include successful generic netlink family registration and all op-table handler symbols resolved. Runtime signals include sequence numbers increasing on multicast requests, valid replies to PHY/interface/MAC/LLSEC commands, coordinator and beacon multicast delivery, and clean unregister on module exit.
