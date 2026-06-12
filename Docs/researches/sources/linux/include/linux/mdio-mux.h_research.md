# Research: sources/linux/include/linux/mdio-mux.h

## Purpose
Declares MDIO mux initialization and teardown helpers for systems where one parent MDIO bus is switched among multiple child buses.

## Important APIs/Data Structures
- `mdio_mux_init()` creates child MDIO buses from firmware description using switch callbacks.
- `mdio_mux_uninit()` tears down the mux and child buses.
- The switch callback receives current and desired child IDs plus caller data.

## Control Flow
A mux driver calls `mdio_mux_init()` with the parent device, firmware node, switch function, optional parent bus, and private data. The MDIO mux core selects child buses before transactions and calls `mdio_mux_uninit()` during removal.

## Dependencies
Forward-declares `struct device`, `struct fwnode_handle`, and `struct mii_bus`; implementation depends on firmware parsing and MDIO core registration.

## Integration Points
Connects hardware MDIO multiplexers, device tree/fwnode child bus descriptions, and the PHY library. The parent-bus argument allows nesting or external parent bus ownership.

## Risks
Switch callbacks must be serialized consistently with MDIO transactions and must restore/select hardware accurately. Incorrect child IDs can direct PHY accesses to the wrong segment. Teardown must unregister children before parent resources disappear.

## Test/Build Signals
Build coverage comes from MDIO mux drivers. Runtime validation should cover child bus enumeration, PHY discovery behind each mux channel, repeated channel switching, and removal cleanup.
