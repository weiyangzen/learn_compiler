# Research: sources/linux/include/uapi/linux/wwan.h

## Purpose
Defines rtnetlink attributes for WWAN network interfaces.

## Important APIs/data structures
Exports an enum with `IFLA_WWAN_UNSPEC`, `IFLA_WWAN_LINK_ID`, and `__IFLA_WWAN_MAX`, plus `IFLA_WWAN_MAX`.

## Control flow
Netlink messages for WWAN links can carry the link ID attribute; parsers use `IFLA_WWAN_MAX` to validate the attribute range.

## Dependencies
The header is self-contained and has no includes.

## Integration points
Used by WWAN drivers, rtnetlink handlers, `ip link`-style tools, and modem/network management stacks.

## Risks
Attribute numbering must stay stable. Missing link ID validation can confuse multi-link WWAN devices.

## Test/build signals
Signals include rtnetlink creation/dump of WWAN links, attribute parser tests, and user-space tool compatibility.
