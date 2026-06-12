# Research: sources/linux/drivers/net/mdio/mdio-mux-mmioreg.c

## Purpose
Implements a generic memory-mapped register MDIO mux where child bus `reg` values are written into selected bits of an 8/16/32-bit register.

## Important APIs/Data Structures
`struct mdio_mux_mmioreg_state` stores mux handle, physical register address, IO size, and mux mask. The switch callback maps the register, updates masked bits, and unmaps it.

## Control Flow
Probe parses the register resource, validates IO width, reads `mux-mask`, verifies every child `reg` value stays within the mask, then calls `mdio_mux_init`. On each switch, it compares current and desired child values, ioremaps the register, read-modify-writes the masked bits, and unmaps. Remove uninitializes mux children.

## Dependencies
Depends on OF address parsing, MDIO mux core, OF MDIO, platform devices, and MMIO accessors.

## Integration Points
Matched by `mdio-mux-mmioreg`. It is a generic binding-driven mux provider using `mdio-parent-bus` plus child bus nodes.

## Risks
Mapping/unmapping on every switch is simple but relatively expensive. Incorrect `mux-mask` or child `reg` values can select unintended hardware paths, so probe validates them. Only 8/16/32-bit registers are supported.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_MMIOREG`. Runtime signals include successful mask validation, child bus registration, register bit changes on child access, and no writes outside the mask.
