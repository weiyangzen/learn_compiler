# Research: sources/linux/drivers/net/phy/sfp.h

## Purpose
This header declares the private interface between the SFP socket implementation and the SFP bus implementation. It defines quirk and socket-operation contracts plus lifecycle functions used by `sfp.c`, `sfp-bus.c`, and upstream phylink users.

## Important APIs and data structures
`struct sfp_quirk` describes vendor/part-specific behavior with an optional capability-adjustment callback and an optional socket fixup callback.

`struct sfp_socket_ops` is implemented by the socket driver. It provides attach/detach, start/stop, signal-rate selection, and ethtool module EEPROM access callbacks.

Declared functions cover PHY attach/detach, link up/down notification, module insert/remove/start/stop, and socket registration/unregistration.

## Control flow
The socket driver registers a socket with `sfp_register_socket()`, passing an opaque `struct sfp` and `sfp_socket_ops`. The bus layer later calls socket ops as upstream drivers attach, start, stop, and request EEPROM data. The socket driver calls bus functions such as `sfp_module_insert()`, `sfp_add_phy()`, and `sfp_link_up()` to notify upstream users about module state.

## Dependencies
The header depends on ethtool module structures, SFP EEPROM and module-capability definitions, `struct phy_device`, `struct sfp_bus`, `struct netlink_ext_ack`, and Linux device model types that are provided through included or surrounding kernel headers.

## Integration points
This is the narrow internal ABI between `sfp.c` and `sfp-bus.c`. Any new socket feature or bus notification generally needs a declaration here and matching implementation on both sides.

## Risks
Because the header exposes opaque pointers and callback contracts, mismatched lifetime assumptions between socket and bus code can cause stale pointer use. Callback additions must preserve locking expectations established by existing users, especially RTNL and state-machine locks.

## Test and build signals
Build signals are successful compilation of both SFP socket and bus objects. Runtime confidence comes indirectly from successful socket registration, upstream attachment, ethtool EEPROM operations, module insertion/removal notifications, and copper SFP PHY attach/detach.
