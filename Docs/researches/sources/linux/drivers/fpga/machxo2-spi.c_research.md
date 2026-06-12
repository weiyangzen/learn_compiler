# Research: sources/linux/drivers/fpga/machxo2-spi.c

## Purpose
This SPI FPGA manager programs Lattice MachXO2 devices over the slave serial sysCONFIG interface. It implements MachXO2-specific ISC commands, page-sized data writes, status polling, refresh, and cleanup.

## Important APIs/Data Structures
The driver uses command macros such as `ISC_ENABLE`, `ISC_ERASE`, `LSC_INITADDRESS`, `LSC_PROGINCRNV`, `ISC_PROGRAMDONE`, `LSC_REFRESH`, and `LSC_READ_STATUS`. Status helper `get_err()` extracts the sysCONFIG error code. `machxo2_ops` implements manager `state`, `write_init`, `write`, and `write_complete`.

## Control Flow
Probe checks `spi->max_speed_hz` against `MACHXO2_MAX_SPEED` and registers the manager. `write_init` rejects partial reconfiguration, enables ISC, erases, waits for not-busy, checks FAIL, and initializes the address. `write` requires the image size to be a multiple of 16-byte pages and prefixes each page with `LSC_PROGINCRNV`. `write_complete` sends program-done, waits for not-busy, checks DONE, refreshes until not busy and error-free, and runs cleanup on failure.

## Dependencies
The file depends on SPI, FPGA manager core, delay helpers, OF/SPI matching, and MachXO2 sysCONFIG command semantics. It does not use GPIOs; all state comes from SPI status commands.

## Integration Points
It binds compatible `lattice,machxo2-slave-spi` and SPI id `machxo2-slave-spi`, registering a manager named `Lattice MachXO2 SPI FPGA Manager`.

## Risks
The write path rejects non-16-byte-aligned payloads. Busy and refresh loops use fixed iteration counts, so slow hardware may report false timeouts. Cleanup itself can fail and only logs an error. Partial reconfiguration is unsupported.

## Test/Build Signals
Build signals include SPI and FPGA manager support. Runtime signals include successful status reads, page write loops with no SPI errors, DONE set after `ISC_PROGRAMDONE`, and refresh reaching DONE/no-error before the max refresh loop.
