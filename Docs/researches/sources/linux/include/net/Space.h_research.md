# Research: sources/linux/include/net/Space.h

## Purpose
This small header declares legacy Ethernet probe entry points used by unified network device probing code. It exists to give old-style drivers a common prototype surface for unit-number-based probing.

## Important APIs and Data Structures
The header declares `ne_probe(int unit)` and `cs89x0_probe(int unit)`, both returning `struct net_device *`. There are no local structures, constants, or inline helpers.

## Control Flow
Legacy probing code calls a probe function with a unit number and receives a registered or allocated `struct net_device *` on success, or an error/NULL convention determined by the implementation. The comment indicates the historical goal of assigning Ethernet adapters names such as `eth0`, `eth1`, and so on.

## Dependencies
The header depends on `struct net_device` being declared by the includer or surrounding include order. It contains no include guard and no explicit includes.

## Integration Points
It integrates legacy NE-compatible and CS89x0 Ethernet probe implementations with generic network device discovery code. The returned `struct net_device` becomes part of the normal networking stack once the implementation registers it.

## Risks
The absence of include guards and explicit `struct net_device` forward declaration makes the header fragile under standalone inclusion. Unit-number probing is a legacy model and can conflict with modern device-managed probing and predictable naming expectations.

## Test and Build Signals
Build coverage requires the relevant legacy Ethernet drivers and include order that already knows `struct net_device`. Runtime signals include successful probe by unit number, expected netdevice naming/registration, and graceful failure for absent hardware.
