# Research: sources/linux/drivers/spi/spi-cadence-xspi.c

## Purpose
Implements the Cadence XSPI flash controller for `spi-mem` operations, with a generic Cadence path and a Marvell CN10 overlay path. It translates SPI memory operations into STIG command sequences, services slave-DMA triggers, and supports a Marvell-specific generic-transfer message path.

## Important APIs/Data Structures
`struct cdns_xspi_dev` holds controller, SDMA, AUX, and Marvell transfer register bases, completions, current chip select, DMA buffer pointers, feature-derived bank count, and variant callbacks. `struct cdns_xspi_driver_data` describes Marvell overlay presence and PHY register defaults. Main APIs are `cadence_xspi_mem_ops`, `marvell_xspi_mem_ops`, `cdns_xspi_mem_op_execute()`, `marvell_xspi_mem_op_execute()`, and the Marvell `transfer_one_message` callback.

## Control Flow
Probe allocates a SPI host, selects variant data, maps `io`, `sdma`, `aux`, and optional Marvell `xfer` resources, validates child chip selects, requests the shared IRQ, configures Marvell clock/PHY when needed, checks the controller magic/features, derives `num_chipselect`, and registers the host. A `spi-mem` operation waits for idle, programs STIG mode, enables interrupts, emits a command sequence and optional data sequence, waits for SDMA and STIG completions, services SDMA by copying through the mapped window, disables interrupts, and checks command status. Marvell B0 message transfers keep a transfer state machine alive across chunks and read back qwords from overlay registers.

## Dependencies
Depends on SPI core, `spi-mem`, platform resources, fwnode child properties, completions, shared IRQs, iopoll helpers, bitfield/log2/bitrev helpers, MMIO accessors, and PM sleep hooks.

## Integration Points
OF compatibles are `cdns,xspi-nor` and `marvell,cn10-xspi-nor`. Flash children provide `reg` chip-select values below `CDNS_XSPI_MAX_BANKS`; ACPI systems may use `spi-tx-bus-width` and `spi-rx-bus-width` properties through `supports_op`.

## Risks
The STIG command packing spans six registers and is sensitive to bus width, dummy byte, data length, and bank fields. SDMA completion and command completion are separate, so lost interrupts can hang operations. Marvell clock, PHY DLL lock, qword readback, and fallback `xferbase` assumptions are variant-specific. Operation size is clamped to the mapped SDMA resource.

## Test/Build Signals
Build with SPI memory support and platform driver support. Runtime signals include correct magic-number probe, PHY configuration printout, child CS validation, successful JEDEC reads, reads/writes across SDMA-size boundaries, Marvell clock changes, suspend/resume reinitialization, and absence of DQS/CRC/bus/invalid-sequence status errors.
