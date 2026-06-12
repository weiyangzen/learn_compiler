# Research: sources/linux/include/net/bareudp.h

## Purpose

This header provides a small helper for recognizing BareUDP rtnetlink devices. BareUDP is represented here only by a netdevice kind check.

## Important APIs/Data Structures

`netif_is_bareudp()` returns true when a `struct net_device` has rtnl link operations and the link kind string is `"bareudp"`. The header declares no BareUDP-specific state structure.

## Control Flow

Callers pass a netdevice to `netif_is_bareudp()`. The helper checks that `rtnl_link_ops` is present, compares the kind string, and returns a boolean. This is typically used by generic code that needs to branch on encapsulation device type.

## Dependencies

It depends on netdevice definitions, basic types, string comparison, and rtnetlink link operation metadata. The semantic contract is tied to BareUDP devices registering their rtnl kind as `"bareudp"`.

## Integration Points

Generic networking paths, tunnel helpers, or device classification code can include this header to identify BareUDP interfaces without depending on BareUDP implementation internals.

## Risks

The helper relies on a string literal match, so renaming the rtnl kind or using a compatible device with a different kind will not match. Callers must pass a valid netdevice pointer; the helper only guards the nested `rtnl_link_ops` pointer.

## Test/Build Signals

Build signals include BareUDP and rtnetlink-enabled networking builds. Runtime signals include correct true results for BareUDP devices and false results for ordinary or unrelated tunnel devices.
