# Research: sources/linux/drivers/iio/dac/lpc18xx_dac.c

## Purpose
This file implements a direct-mode IIO voltage-output DAC driver for the NXP LPC18xx DAC block. It supports a single 10-bit output channel and explicitly does not implement hardware interrupts or DMA.

## Important APIs/Data Structures
`struct lpc18xx_dac` holds the `vref` regulator, MMIO base, mutex, and peripheral clock. Register definitions cover `LPC18XX_DAC_CR` and `LPC18XX_DAC_CTRL`, including the 10-bit value field, bias bit, and DMA enable bit. The channel spec exposes separate raw and scale attributes.

## Control Flow
Probe allocates an IIO device, maps the MMIO resource, gets the peripheral clock and `vref` regulator, enables both, clears control and data registers, and registers the IIO device. Raw reads load the control register and extract the shifted 10-bit value. Scale reads report `vref` in millivolts over `2^10`. Raw writes validate the 10-bit range, build a control-register value with bias enabled and the DAC code shifted into place, then under lock write `CR` and set the DMA enable bit in `CTRL`.

## Dependencies
The driver depends on platform-device probing, MMIO accessors, clock management, regulator management, mutex serialization, and IIO direct mode. OF matching uses `nxp,lpc1850-dac`.

## Integration Points
The IIO integration is one output voltage channel with raw and scale. Hardware resources come from the platform resource, an unnamed clock, and a `vref` supply. Remove unregisters the IIO device, clears control state, disables the clock, and disables the regulator.

## Risks
Writes enable the `LPC18XX_DAC_CTRL_DMA_ENA` bit even though DMA support is listed as unsupported; this appears to be part of the required analog update path and should not be refactored without hardware knowledge. There is no power-management callback, so runtime state is simple but always tied to probe/remove. Scale depends on live regulator voltage.

## Test/Build Signals
Driver registration is through `module_platform_driver(lpc18xx_dac_driver)`. Probe errors identify MMIO, clock, regulator, clock-enable, regulator-enable, and IIO registration failures. Runtime validation should cover raw boundary checks, scale reporting from `vref`, register clearing at probe/remove, and concurrent raw writes through the mutex.
