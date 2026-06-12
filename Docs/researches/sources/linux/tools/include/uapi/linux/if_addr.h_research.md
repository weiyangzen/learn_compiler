# Research: sources/linux/tools/include/uapi/linux/if_addr.h

## Purpose

`if_addr.h` defines rtnetlink address message layout, address attributes, address flags, cache timing information, and address protocol identifiers.

## Important APIs and Data Structures

`struct ifaddrmsg` carries family, prefix length, flags, scope, and interface index. Attribute IDs include `IFA_ADDRESS`, `IFA_LOCAL`, `IFA_LABEL`, `IFA_BROADCAST`, `IFA_CACHEINFO`, `IFA_FLAGS`, `IFA_RT_PRIORITY`, `IFA_TARGET_NETNSID`, and `IFA_PROTO`. `struct ifa_cacheinfo` carries preferred lifetime, valid lifetime, creation timestamp, and update timestamp. Macros include `IFA_F_*`, `IFA_RTA()`, and `IFA_PAYLOAD()`.

## Control Flow

Rtnetlink address messages place `ifaddrmsg` after the netlink header, followed by aligned attributes. Userspace parses the fixed header, then walks attributes to distinguish prefix address, local address, flags extension, lifetimes, and protocol source.

## Dependencies

The file includes `<linux/types.h>` and `<linux/netlink.h>` for fixed-width types and netlink alignment/payload helpers.

## Integration Points

It integrates IP address management tools, route notifications, network namespace IDs, and rtnetlink address dump/change operations.

## Risks

The comment on `IFA_ADDRESS` versus `IFA_LOCAL` is important for point-to-point links. If `IFA_FLAGS` is present, it supersedes the `ifa_flags` byte. Lifetime timestamps are in hundredths of seconds, not nanoseconds or jiffies.

## Test and Build Signals

Signals include address add/delete/dump tests, point-to-point address parsing, extended flags round trips, and cacheinfo lifetime checks from rtnetlink notifications.
