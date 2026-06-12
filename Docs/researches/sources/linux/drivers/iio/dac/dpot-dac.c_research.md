# Research: sources/linux/drivers/iio/dac/dpot-dac.c

## Purpose
This file provides a DAC-emulation IIO driver that uses an IIO digital potentiometer channel as a variable resistor in a voltage divider fed by a `vref` regulator. It converts resistance-channel raw/scale behavior into a single voltage output channel.

## Important APIs/Data Structures
`struct dpot_dac` stores the `vref` regulator, consumed IIO channel named `dpot`, and computed maximum resistance. The single `dpot_dac_iio_channel` exposes output voltage raw and scale, with raw availability forwarded from the digital potentiometer. The IIO callbacks are `dpot_dac_read_raw()`, `dpot_dac_read_avail()`, and `dpot_dac_write_raw()`.

## Control Flow
Probe allocates the IIO device, gets the `vref` regulator and `dpot` IIO channel, verifies that the consumed channel type is `IIO_RESISTANCE`, computes the maximum resistance from the consumed channel's max raw value and scale, enables the regulator, and registers the IIO device. Raw reads/writes pass through directly to the digital potentiometer. Scale reads transform the dpot resistance scale into output-voltage scale using the regulator voltage and computed maximum ohms.

## Dependencies
The driver depends on the IIO consumer API, an upstream IIO resistance provider named `dpot`, and a `vref` regulator. It uses platform-device and OF matching with compatible `dpot-dac`.

## Integration Points
This driver bridges two IIO roles: it consumes an `IIO_RESISTANCE` channel and registers a new `IIO_VOLTAGE` output device. Device-tree or platform firmware must wire both the `dpot` channel and `vref` supply. It uses direct mode only and forwards raw availability through `iio_read_avail_channel_raw()`.

## Risks
Scale conversion has several paths depending on the dpot provider's scale representation; unusual scale formats are rejected. `regulator_get_voltage()` is used during reads, so regulator errors or changing voltage affect scale reporting. The driver assumes the analog circuit matches the documented voltage-divider topology.

## Test/Build Signals
The module is registered through `module_platform_driver(dpot_dac_driver)`. Probe failures identify missing regulator, missing dpot channel, wrong channel type, unavailable max raw value, unsupported scale, regulator enable failure, or IIO registration failure. Runtime validation should test raw pass-through, raw availability, scale conversion for integer/fractional/log2 provider scales, and regulator disable on remove.
