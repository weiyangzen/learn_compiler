# Research: sources/linux/drivers/fpga/xilinx-spi.c

## Purpose
This SPI transport driver loads Xilinx Spartan-6 and 7 Series FPGA firmware over the slave-serial configuration interface while delegating control-pin sequencing to the shared Xilinx core.

## Important APIs/Data Structures
The driver allocates `struct xilinx_fpga_core`, fills `dev` with the SPI device, and sets `write` to `xilinx_spi_write()`. The write callback chunks the firmware stream into at most `SZ_4K` SPI transfers.

## Control Flow
Probe allocates the core and calls `xilinx_core_probe()`. During programming, `xilinx-core.c` handles PROGRAM_B/INIT_B/DONE and invokes `xilinx_spi_write()` for data. The SPI write callback loops over the buffer, calls `spi_write()` for each stride, logs and returns on transfer error, and advances until all bytes are sent.

## Dependencies
The file depends on SPI core APIs, OF/SPI device matching, module registration, and the local Xilinx core contract.

## Integration Points
It binds by SPI ID `fpga-slave-serial` and OF compatible `xlnx,fpga-slave-serial`. It is one transport implementation for the manager registered by `xilinx-core.c`.

## Risks
No transport-level retry is implemented. Large bitstreams are serialized synchronously. Correct CCLK behavior and mode settings depend on the SPI controller and device-tree configuration.

## Test/Build Signals
Build success requires SPI and Xilinx core symbols. Runtime signals are successful SPI probe, GPIO acquisition through the core, successful chunked `spi_write()` calls, and DONE observed by the shared completion path.
