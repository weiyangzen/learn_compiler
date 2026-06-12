# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-spi.c

## Purpose
Implements the helper-layer view of SPI4 packet interfaces, including port enumeration, PKO/IPD configuration differences, interface start-up, and basic link reporting.

## Important APIs/Data Structures
- `__cvmx_helper_spi_enumerate()` and `__cvmx_helper_spi_probe()` determine whether the interface is a generic 16-port SPI link or a 10-port SPI4000-connected setup.
- `__cvmx_helper_spi_enable()` enables IPD-side CRC checking and starts the SPI interface.
- `__cvmx_helper_spi_link_get()` and `__cvmx_helper_spi_link_set()` provide helper-level link semantics.
- Uses `CVMX_HELPER_SPI_TIMEOUT` and SPI4000 detection helpers.

## Control Flow
Enumeration and probe first test for simulation and `cvmx_spi4000_is_present(interface)`. Generic SPI assumes 16 ports and enables PKO L2 CRC insertion for all ports on the interface; SPI4000 assumes 10 ports and leaves CRC handling to the external device. Probe always finishes by calling `__cvmx_helper_setup_gmx()`. Enable then walks every IPD port on the interface, forces PIP CRC checking, and for real hardware starts the SPI interface in duplex mode through `cvmx_spi_start_interface()`, optionally followed by `cvmx_spi4000_initialize()`. Link-get reports a synthetic 10 Gbps full-duplex link in simulation and on generic SPI, while SPI4000 mode reads in-band speed/duplex bits from the device. Link-set is intentionally a no-op because SPI4000 already performed any necessary setup while generic SPI has no detailed link information.

## Dependencies
Depends on SPI core support from `cvmx-spi.h`, SPI4000 helper routines, helper port translation, PKO/PIP register definitions, and interrupt-enable helpers for SPX, STX, and GMX blocks.

## Integration Points
The generic helper initialization and link API route all SPI-mode interfaces through this file. It also bridges to the deeper SPI state machine implemented in `cvmx-spi.c`.

## Risks
Generic SPI uses optimistic synthetic link status because it cannot introspect the far-end state. Misdetecting SPI4000 presence changes both port count and CRC ownership. Startup failures in the lower SPI core are not deeply surfaced here beyond whether helper enable succeeds.

## Test/Build Signals
Validation comes from successful interface start, enabled interrupt masks, and sane link reports. SPI4000-specific behavior can be checked by observing 10-port enumeration and in-band link-speed changes.
