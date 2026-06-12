# Research: sources/linux/net/dsa/netlink.h

## Purpose
This header exposes the DSA rtnetlink link operations object to the DSA core.

## Important APIs and Data Structures
It declares `extern struct rtnl_link_ops dsa_link_ops __read_mostly`.

## Control Flow
There is no executable control flow. The declaration lets module initialization register and unregister the link kind implemented in `netlink.c`.

## Dependencies
Consumers need rtnetlink definitions through included or prior headers.

## Integration Points
`dsa.c` calls `rtnl_link_register(&dsa_link_ops)` and `rtnl_link_unregister(&dsa_link_ops)`.

## Risks
The declaration must match the definition in `netlink.c`; otherwise DSA module link or registration fails.

## Test and Build Signals
Compilation and successful DSA rtnetlink kind registration are the key signals.
