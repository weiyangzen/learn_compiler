# Research: sources/linux/drivers/net/dsa/mv88e6xxx/port.h

## Purpose

This header defines the Marvell 88E6xxx port register map, bit masks, chip product IDs, policy constants, LED control fields, and exported per-port helper prototypes. It is the contract between port register implementation code and the rest of the mv88e6xxx driver.

## Important APIs and Data Structures

- Register constants cover port status, MAC control, jamming/flow control, switch ID, port control registers, VLAN map, default VLAN, association vector, ATU control, priority override, policy control, EtherType, counters, LED control, priority remap tables, and hidden register access.
- Product identifiers such as `MV88E6XXX_PORT_SWITCH_ID_PROD_6390`, `MV88E6XXX_PORT_SWITCH_ID_PROD_6393X`, and `MV88E6XXX_PORT_SWITCH_ID_PROD_6361` are used to branch chip-specific behavior.
- Public prototypes expose all port operations implemented in `port.c` and `port_hidden.c`.
- The LED setup API is conditional on `CONFIG_NET_DSA_MV88E6XXX_LEDS`; otherwise `mv88e6xxx_port_setup_leds()` is an inline no-op.

## Control Flow

The header itself has no runtime control flow. Its constants define how implementation code builds register values and decodes register fields. Conditional compilation changes the LED setup call from an external function to a no-op inline helper when LED support is absent.

## Dependencies

The header includes `chip.h` for `struct mv88e6xxx_chip`, enums, and chip operation structures. It also assumes Linux types and macros available through included kernel headers in users of this file, such as `u16`, `bool`, `BIT()`, and `GENMASK()`.

## Integration Points

`port.c`, `port_hidden.c`, and other mv88e6xxx modules include this header to program port registers. Chip setup tables reference the declared functions as operation callbacks. TCAM, SerDes, PTP, DSA bridge, and phylink flows depend on the constants here for consistent register programming.

## Risks

The register map aliases offsets across chip families, so misusing a constant for the wrong family can target a different function. Some constants encode hardware errata or undocumented fields, especially `MV88E6XXX_PORT_RESERVED_1A`. Product IDs must match hardware documentation exactly. The inline LED no-op can hide missing LED setup when the config option is disabled.

## Test and Build Signals

Compile coverage is the primary signal because this header is widely included. Build failures will expose prototype drift, missing enum definitions, or incompatible type changes. Runtime validation comes from exercising the corresponding implementation functions on hardware variants.
