# Research: sources/linux/drivers/iio/dac/ad5592r-base.c

## Purpose
This is the shared IIO core for AD5592R/AD5593R mixed-signal devices. It abstracts transport through `ad5592r_rw_ops` and implements DAC outputs, ADC inputs, temperature channel handling, scale/range selection, firmware-defined pin modes, optional GPIO registration, reset, regulator handling, and device registration.

## Important APIs/Data Structures
`struct ad5592r_state` comes from the companion header and holds the transport ops, cached DAC values, cached control register, channel mode/off-state arrays, GPIO state, regulator, and locks. `ad5592r_rw_ops` supplies `write_dac`, `read_adc`, `reg_write`, `reg_read`, and `gpio_read`. `ad5592r_info` provides `.read_raw`, `.write_raw`, and `.write_raw_get_fmt`. Dynamically allocated IIO channel specs are built by `ad5592r_alloc_channels()` from firmware child-node properties.

## Control Flow
`ad5592r_probe()` allocates state, enables optional `vref`, initializes scale values, resets the chip by GPIO or register command, configures internal/external reference selection, allocates IIO channels, applies channel modes, registers the IIO device, then registers a GPIO chip if any pins are configured as GPIO. Raw writes go only to output channels and cache DAC values. ADC reads trigger the transport op and validate the returned channel tag. Scale writes update ADC or DAC range bits in `AD5592R_REG_CTRL`.

## Dependencies
The file depends on IIO core, regulator consumer APIs, GPIO descriptor and GPIO chip APIs, firmware property APIs, mutex cleanup guards, and `dt-bindings/iio/adi,ad5592r.h` mode/off-state constants. It only depends on bus-specific behavior through `ad5592r_rw_ops`.

## Integration Points
SPI and I2C wrappers call `ad5592r_probe()` and `ad5592r_remove()` and import/export namespace `IIO_AD5592R`. Firmware child nodes define per-pin `reg`, `adi,mode`, and `adi,off-state`; those settings determine IIO channel allocation and GPIO availability. The optional `reset` GPIO and optional `vref` regulator alter reset/reference behavior.

## Risks
GPIO registration happens after IIO registration, so GPIO init failure requires explicit IIO unregister cleanup. Channel configuration verification only reads back `AD5592R_REG_ADC_EN`, so other register writes may fail silently only through direct return checks. The shared GPIO and IIO paths use separate locks, so changes spanning GPIO direction and ADC/DAC modes must preserve locking discipline. The temperature offset/scale math depends on integer formulas and reference voltage availability.

## Test/Build Signals
Compile coverage needs the shared object plus at least one bus wrapper importing `IIO_AD5592R`. Runtime signals include successful probe with internal and external reference, child-node channel allocation for DAC, ADC, DAC+ADC, GPIO, and unused modes, GPIO direction/read/write behavior, scale_available output, ADC channel-tag validation, and remove-time reset/regulator cleanup.
