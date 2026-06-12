# Research: sources/linux/drivers/fpga/lattice-sysconfig-spi.c

## Purpose
This SPI transport driver adapts the shared Lattice sysCONFIG core to slave SPI programming, currently for ECP5-compatible devices. It supplies command transfer and bitstream burst callbacks, validates SPI speed, and delegates manager registration to `sysconfig_probe()`.

## Important APIs/Data Structures
The driver fills `struct sysconfig_priv` callbacks: `sysconfig_spi_cmd_transfer()`, `sysconfig_spi_bitstream_burst_init()`, `sysconfig_spi_bitstream_burst_write()`, and `sysconfig_spi_bitstream_burst_complete()`. `ecp5_spi_max_speed_hz` provides per-compatible speed policy through OF match data or SPI id `driver_data`.

## Control Flow
Probe allocates private state, obtains maximum SPI speed from OF match or id table, rejects over-speed devices, stores the device and callbacks, then calls the sysCONFIG core probe. Burst init sends `SYSCONFIG_LSC_BITSTREAM_BURST` while locking the SPI bus and holding chip select with `cs_change`. Burst writes stream chunks through locked SPI transfers, and complete unlocks the bus then toggles chip select with an empty write.

## Dependencies
This file depends on SPI core, OF matching, and the local `lattice-sysconfig.h` core contract. It must be paired with `lattice-sysconfig.c`, which owns GPIO handling, ISC state machine, and FPGA manager ops.

## Integration Points
The compatible string is `lattice,sysconfig-ecp5`; the SPI id is `sysconfig-ecp5`. The transport callbacks are invoked by the sysCONFIG manager core during `write_init`, `write`, and `write_complete`.

## Risks
The SPI bus remains locked for the whole burst, so every failure path must unlock. The complete callback relies on an empty SPI write to toggle chip select; controller behavior must support this. Unsupported or missing match data rejects probe.

## Test/Build Signals
Build signals include SPI, OF, and the Lattice sysCONFIG core. Runtime signals include manager registration named `Lattice sysCONFIG FPGA Manager`, rejected excessive SPI speed, locked-burst transfer success, and a final CS toggle after programming.
