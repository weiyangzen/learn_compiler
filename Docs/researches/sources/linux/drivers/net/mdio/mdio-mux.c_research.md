# Research: sources/linux/drivers/net/mdio/mdio-mux.c

## Purpose
Provides the common MDIO bus multiplexer framework. It creates child `mii_bus` instances that switch a shared parent bus before forwarding MDIO operations.

## Important APIs/Data Structures
Exports `mdio_mux_init` and `mdio_mux_uninit`. Internal structures are `struct mdio_mux_parent_bus` and `struct mdio_mux_child_bus`, tracking parent bus, current child selection, switch callback, and child bus list.

## Control Flow
`mdio_mux_init` finds the parent bus through `mdio-parent-bus` or uses a supplied bus, allocates parent state, iterates child nodes with `reg` properties, allocates child buses, wires supported C22/C45 callbacks, and registers each child with OF MDIO. Child read/write callbacks take the parent bus MDIO lock with mux nesting, call the switch callback, update `current_child`, and forward the transaction to the parent bus. Uninit unregisters and frees all child buses and releases the parent device reference.

## Dependencies
Depends on OF MDIO, PHYLIB, MDIO bus locking, platform/device APIs, and callers that provide a switch callback.

## Integration Points
Used by all `mdio-mux-*` providers in this directory. It is the central integration layer between hardware-specific selectors and normal PHY discovery on child buses.

## Risks
Switch callbacks run under the parent MDIO lock and must not deadlock against parent operations. Probe defers when the parent bus is not available. Failed child registration can still leave other child buses active unless no acceptable children exist.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX`. Runtime signals include child bus IDs like `mdio_mux-<parent>.<reg>`, deferred probe until parent availability, correct forwarding of C22/C45 callbacks, and clean unregister/free on provider remove.
