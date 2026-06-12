# Research: sources/linux/drivers/fpga/lattice-sysconfig.h

## Purpose
This header defines the shared Lattice sysCONFIG command constants, status bits, poll timing constants, private callback structure, and `sysconfig_probe()` prototype used by transport-specific sysCONFIG drivers.

## Important APIs/Data Structures
Command macros include `SYSCONFIG_ISC_ENABLE`, `SYSCONFIG_ISC_DISABLE`, `SYSCONFIG_ISC_ERASE`, `SYSCONFIG_LSC_READ_STATUS`, `SYSCONFIG_LSC_CHECK_BUSY`, `SYSCONFIG_LSC_REFRESH`, `SYSCONFIG_LSC_INIT_ADDR`, and `SYSCONFIG_LSC_BITSTREAM_BURST`. Status bits include DONE, BUSY, FAIL, and ERR. `struct sysconfig_priv` carries optional GPIOs, device pointer, command transfer callback, and bitstream burst callbacks.

## Control Flow
The header has no runtime control flow, but its callback contract drives `lattice-sysconfig.c`: the core sends short commands through `command_transfer`, starts a transport-specific burst, writes bitstream fragments, and completes the burst before final status checks.

## Dependencies
It assumes inclusion after kernel headers that define `BIT`, `GENMASK`, `struct gpio_desc`, `struct device`, and `size_t`. The implementation files supply those includes before using this header.

## Integration Points
`lattice-sysconfig.c` consumes the commands and structure. `lattice-sysconfig-spi.c` fills the callback slots and calls `sysconfig_probe()`. Future I2C or parallel transports could integrate through the same structure.

## Risks
Because command bytes are literal arrays, mistakes in opcode definitions affect all transports. The callback interface assumes the transport can keep a burst active across multiple writes and then complete it cleanly.

## Test/Build Signals
Build signals include both core and transport compiling with a consistent `struct sysconfig_priv`. Runtime validation is indirect through successful sysCONFIG manager probe, status polling, burst writes, and DONE detection.
