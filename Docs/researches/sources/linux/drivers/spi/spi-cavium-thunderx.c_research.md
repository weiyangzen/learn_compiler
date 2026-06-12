# Research: sources/linux/drivers/spi/spi-cavium-thunderx.c

## Purpose
Provides the PCI glue for Cavium ThunderX SPI controllers. It adapts the shared Cavium/OCTEON MPI transfer engine to ThunderX PCI BAR layout, clock acquisition, and PCI device registration.

## Important APIs/Data Structures
Uses `struct octeon_spi` from `spi-cavium.h`, filling BAR-mapped register base, ThunderX register offsets, clock pointer, and system frequency. Main functions are `thunderx_spi_probe()`, `thunderx_spi_remove()`, and the shared `octeon_spi_transfer_one_message()`.

## Control Flow
Probe allocates a SPI host, enables the PCI device with managed PCI helpers, requests regions, maps BAR0, sets register offsets at `0x1000` plus MPI offsets, enables an unnamed clock, falls back to a 700 MHz default if the clock rate is zero, advertises half-duplex operation, supported SPI modes, four chip selects, 8-bit words, and max speed, then registers the controller. Remove unregisters, writes zero to the config register, and releases the host reference.

## Dependencies
Depends on PCI core helpers, managed PCI BAR mapping, clock APIs, SPI controller APIs, and the shared Cavium transfer implementation/header.

## Integration Points
Binds PCI vendor Cavium device `0xa00b`. It shares all transfer semantics with OCTEON via `spi-cavium.c`, while setting `SPI_CONTROLLER_HALF_DUPLEX` to match ThunderX behavior.

## Risks
Clock discovery is critical because transfer divisors are computed from `sys_freq`; the fallback rate may be inaccurate on unusual systems. The shared polling path has no timeout around the busy bit. Register offsets differ from OCTEON, so any BAR layout mismatch breaks all accesses.

## Test/Build Signals
Build with PCI, clock, and Cavium SPI support. Runtime checks should cover PCI probe/remove, BAR mapping, clock-rate logging, transfers at several speeds below `OCTEON_SPI_MAX_CLOCK_HZ`, half-duplex behavior, and config-register cleanup on remove.
