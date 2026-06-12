# Research: sources/linux/drivers/spi/spi-cavium-octeon.c

## Purpose
Provides the platform-device glue for Cavium OCTEON SPI controllers. It maps OCTEON MPI registers, supplies register offsets and system clock rate to the shared Cavium transfer engine, and registers a four-chip-select SPI host.

## Important APIs/Data Structures
The file uses `struct octeon_spi` from `spi-cavium.h` as private controller data and assigns its `register_base`, `sys_freq`, and register offsets. The main callbacks are `octeon_spi_probe()`, `octeon_spi_remove()`, and the shared `octeon_spi_transfer_one_message()`.

## Control Flow
Probe allocates a SPI host with Cavium private data, maps the first MMIO resource, gets the IO clock from `octeon_get_io_clock_rate()`, sets OCTEON register offsets, advertises four native chip selects, mode bits, 8-bit words, and max speed, then registers the controller. Remove unregisters the controller, writes zero to the config register to clear CS enable bits and return hardware to a known state, and drops the host reference.

## Dependencies
Depends on platform device APIs, OF matching, OCTEON architecture support for `octeon_get_io_clock_rate()`, MMIO `readq/writeq` through the shared Cavium code, and the Linux SPI controller core.

## Integration Points
Binds to `cavium,octeon-3010-spi` device-tree nodes. It integrates with `spi-cavium.c` for message execution and `spi-cavium.h` for MPI register descriptions shared with ThunderX.

## Risks
The driver assumes OCTEON register offsets and a valid architecture-specific IO clock. It uses polling in the shared transfer path, so a stuck busy bit can spin indefinitely. Clearing the config register during remove is important because CSENA bits may otherwise leave external devices selected.

## Test/Build Signals
Build coverage requires Cavium/OCTEON platform support plus the shared Cavium SPI object. Runtime signals are successful platform probe, correct IO clock-derived speeds, transfers on CS0-CS3, CPOL/CPHA/CS_HIGH/LSB/3WIRE modes, and remove leaving the MPI config register cleared.
