# Research: sources/linux/drivers/spi/spi-mpfs.c

## Purpose
`spi-mpfs.c` implements the hard Microchip PolarFire SoC SPI controller driver. It handles native/GPIO chip select, clock generator modes, frame sizing, FIFO polling transfers, and interrupt-reported RX/TX error conditions.

## Important APIs/data structures
- `struct mpfs_spi` stores MMIO base, clock, TX/RX pointers, calculated clock generator settings, pending slave-select register value, IRQ, byte counters, and bytes per SPI frame.
- Helpers cover MMIO access, controller enable/disable, FIFO read/write, frame count/size programming, chip select, mode, and clock generation.
- SPI callbacks are setup, set_cs, prepare_message, and transfer_one.

## Control flow
Probe allocates a host, reads `num-cs`, sets supported modes and bits-per-word range, maps registers, requests a shared IRQ, enables the clock, initializes master Motorola mode, frame size, interrupts, direct CS mode, and controller enable, then registers the host. Setup initializes active-high native CS lines to inactive. `set_cs` records pending CS state and only deasserts immediately; asserting is deferred until just before FIFO writes to avoid spurious clock/MOSI transitions while the controller is reconfigured. Message preparation sets CPOL/CPHA. Transfers calculate and program the clock generator, set frame size, reset FIFOs, write pending CS state, then loop writing and reading FIFO batches until TX length is exhausted before finalizing the transfer.

## Dependencies
The driver depends on platform/OF, clocks, shared IRQs, SPI core, and MMIO accessors. Source-visible module wiring uses `module_platform_driver(mpfs_spi_driver)` and `MODULE_DEVICE_TABLE(of, mpfs_spi_dt_ids)`.

## Integration points
The OF compatible is `microchip,mpfs-spi`; platform driver name is `microchip-spi`. It supports CPOL, CPHA, CS_HIGH, GPIO descriptors, native direct CS, and 1-32 bits-per-word.

## Risks
FIFO read/write helpers spin on status bits without explicit timeout. Frame count programming contains documented hardware-specific behavior for `FRAMESUP`, so changes are risky across revisions. CS assertion is deliberately deferred; callers that assume immediate assertion may misinterpret signal timing. The file defines no active PM ops (`MICROCHIP_SPI_PM_OPS (NULL)`).

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, PM macro value, and module metadata. Runtime validation should include probe log `Registered SPI controller`, native and GPIO CS behavior, active-high CS setup, 8/16/32-bit transfers, RX/TX-only transfers, and IRQ logs for RX overflow or TX underflow.
