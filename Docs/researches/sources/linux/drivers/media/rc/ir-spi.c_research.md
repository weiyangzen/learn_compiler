# Research: sources/linux/drivers/media/rc/ir-spi.c

## Purpose
This SPI driver exposes an IR LED as an rc-core raw transmitter. It converts pulse/space durations into SPI bit patterns at the selected carrier frequency.

## Important APIs/Data Structures
`struct ir_spi_data` stores frequency, active-low flag, pulse/space 16-bit patterns, `rc_dev`, SPI device, and regulator. Important functions are `ir_spi_probe()`, `ir_spi_tx()`, `ir_spi_set_tx_carrier()`, and `ir_spi_set_duty_cycle()`.

## Control Flow
Probe obtains the regulator, allocates an `RC_DRIVER_IR_RAW_TX` device, installs transmit/carrier/duty callbacks, reads `led-active-low` and `duty-cycle` properties, initializes default 38 kHz frequency, and registers rc-core. Transmit converts each pulse/space duration from microseconds into carrier cycles, expands it into a `u16` pattern buffer, enables the regulator, sends one SPI transfer, disables the regulator, and returns the transmitted count.

## Dependencies
It depends on SPI core, regulator framework, device properties/OF match, rc-core raw TX APIs, and kernel math helpers.

## Integration Points
rc-core transmit APIs call `tx_ir`, `s_tx_carrier`, and `s_tx_duty_cycle`. Device tree matches `ir-spi-led`; the regulator supply is named `irda_regulator`.

## Risks
Large transmit buffers allocate proportional to total carrier cycles, so long signals can consume memory. Carrier is limited by SPI max speed divided by 16. Duty-cycle computation uses a 16-bit pattern and active-low inversion, so boundary duty values need care.

## Test/Build Signals
Validation includes probe with regulator/property data, carrier rejection above SPI limit or zero, duty-cycle pattern correctness for active-high/low LEDs, successful SPI transfer, and rc-core raw TX operation.
