# Research: sources/linux/drivers/spi/spi-cs42l43.c

## Purpose
Implements the SPI master embedded in the Cirrus Logic CS42L43 MFD. It exposes the internal controller to attached smart amplifiers, supports OF child-node binding or ACPI/software-node sidecar creation, and moves data through CS42L43 regmap FIFOs.

## Important APIs/Data Structures
`struct cs42l43_spi` stores device, regmap, and SPI controller pointers. Important helpers are `cs42l43_spi_tx()`, `cs42l43_spi_rx()`, `cs42l43_transfer_one()`, `cs42l43_prepare_message()`, hardware prepare/unprepare callbacks, and ACPI/software-node helpers for bridge amplifiers. `cs42l43_clock_divs` maps requested transfer speed to hardware divider index.

## Control Flow
Probe gets the parent `struct cs42l43`, allocates private state and a SPI host, sets half-duplex controller callbacks and speed/bpw limits, enables runtime PM, programs FIFO thresholds and stall/watchdog registers, assigns the controller fwnode from an OF `spi` child or creates ACPI sidecar software nodes, registers the controller, and optionally instantiates two `cs35l56` amplifier devices. For each message, mode bits and GPIO-CS behavior are programmed into `SPI_CONFIG1`; transfer setup chooses a clock divider, configures read or write length, starts the transaction, then streams data through TX/RX data registers in FIFO-sized blocks using poll timeouts.

## Dependencies
Depends on the CS42L43 MFD/regmap, CS42L43 register definitions, GPIO descriptors and software-node GPIO namespace, ACPI/fwnode helpers, platform devices, runtime PM, and SPI controller APIs.

## Integration Points
Binds platform ID `cs42l43-spi` created by the parent MFD. It may expose OF-described children or synthesize `cs35l56-left` and `cs35l56-right` SPI devices from ACPI sidecar metadata and speaker-ID GPIOs/properties.

## Risks
The controller is half-duplex, so simultaneous TX/RX transfers are unsupported. Transfer lengths are capped at `65532` and encoded as `len - 1`. Clock selection returns `-EINVAL` if no divider can meet the requested speed. Sidecar software-node setup is binding-sensitive and can affect amplifier enumeration.

## Test/Build Signals
Build with MFD_CS42L43, regmap, GPIO software nodes, ACPI/OF as applicable, PM, and SPI. Runtime signals include smart amplifier enumeration, correct speaker-id propagation, GPIO and internal CS behavior, 8/16/32-bit half-duplex transfers, FIFO poll timeouts, and runtime PM prepare/unprepare register writes.
