# Research: sources/linux/net/ieee802154/nl_policy.c

## Purpose

`nl_policy.c` defines the netlink attribute validation policy for the older IEEE 802.15.4 generic netlink family.

## Important APIs and Data Structures

- `ieee802154_policy[IEEE802154_ATTR_MAX + 1]` maps UAPI IEEE802154 attributes to netlink policy entries.
- Attribute types cover strings, u8/u16/u32/s8/s32/u64 hardware addresses, fixed-length byte arrays, and LLSEC payload fields.
- `NLA_HW_ADDR` is defined as `NLA_U64` for hardware-address attributes.

## Control Flow

There is no runtime control flow beyond generic netlink using this policy during attribute validation. The policy constrains handler inputs before command-specific parsing in `nl-phy.c` and `nl-mac.c`.

## Dependencies

It depends on kernel netlink policy definitions and UAPI IEEE 802.15.4 attribute IDs from `linux/nl802154.h`.

## Integration Points

`netlink.c` assigns this policy to `nl802154_family`. Handlers in `nl-phy.c` and `nl-mac.c` rely on the declared type and length guarantees when reading attributes.

## Risks

Incorrect policy types can allow malformed data into command handlers or reject valid userspace messages. Fixed lengths for ED lists, channel page lists, LLSEC keys, and command bitmaps must match UAPI expectations. Hardware addresses are represented as u64 in this policy while handlers sometimes use raw-byte helpers, so endian handling must remain consistent.

## Test and Build Signals

Build signals include the exported policy symbol resolving for the generic netlink family. Runtime signals include invalid attribute types rejected before handlers run, correct acceptance of fixed-size LLSEC and channel attributes, and no out-of-bounds reads in command-specific parsing.
