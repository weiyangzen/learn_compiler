# Research: sources/linux/drivers/net/mdio/mdio-bitbang.c

## Purpose
Implements the MDIO protocol in software for low-level drivers that can toggle MDC/MDIO pins through callbacks.

## Important APIs/Data Structures
Exports `mdiobb_read_c22`, `mdiobb_write_c22`, `mdiobb_read_c45`, `mdiobb_write_c45`, `alloc_mdio_bitbang`, and `free_mdio_bitbang`. The key input is `struct mdiobb_ctrl` with `struct mdiobb_ops` callbacks for setting MDC, MDIO direction, MDIO output, and reading MDIO input.

## Control Flow
Read/write operations emit preamble, start/opcode, PHY address, register/device address, turnaround, and data bits with nanosecond delays. C45 operations add an address phase before the data phase. Allocation creates a `mii_bus` wired to these callbacks and takes a module reference on the callback owner.

## Dependencies
Depends on `linux/mdio-bitbang.h`, delay primitives, module reference counting, and callers that provide electrically correct GPIO or pin-control operations.

## Integration Points
Used by `mdio-gpio.c` and any other provider that wants a software MDIO bus. It supports both C22 and C45 through the standard `mii_bus` callback surface.

## Risks
Timing depends on delay accuracy and callback latency. Broken turnaround handling returns `0xffff` for undriven reads unless masked. Callers must configure direction correctly and must free the bus through `free_mdio_bitbang` to drop the owner reference.

## Test/Build Signals
Build under `CONFIG_MDIO_BITBANG`. Runtime signals include correct PHY scanning through a GPIO-backed bus, C45 address/read/write sequences, and stable behavior on PHYs requiring extra preamble.
