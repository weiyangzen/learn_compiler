# Research: sources/linux/drivers/iio/adc/lpc18xx_adc.c

## Purpose
This platform driver supports the NXP LPC18xx ADC as an eight-channel IIO direct-mode voltage device. It deliberately omits hardware triggers, burst mode, interrupts, and DMA, using polled single conversions instead.

## Important APIs and Data Structures
`struct lpc18xx_adc` stores the reference regulator, MMIO base, device, mutex, clock, and precomputed control-register value. `lpc18xx_adc_iio_channels` defines eight voltage channels with raw and shared scale info.

## Control Flow
Probe maps registers, enables the ADC clock through devm helpers, gets and enables `vref`, calculates a clock divider to keep ADC clock at or below 4.5 MHz, writes the powered-up control register, installs cleanup actions, and registers IIO. Raw reads lock the ADC, write channel select and start bits, poll the global data register for conversion done, extract the 10-bit sample, unlock, and return it. Scale reads use the regulator voltage divided by 2^10.

## Dependencies
The driver depends on platform MMIO resources, an enabled clock, a `vref` regulator, IIO, `readl_poll_timeout()`, and mutexes.

## Integration Points
OF compatible is `nxp,lpc1850-adc`; driver name is `lpc18xx-adc`. Cleanup clears the control register and disables the regulator through devm actions.

## Risks
Polling timeout is extremely short, based on 3 to 9 microsecond polling values, so slow clock configuration or hardware stalls can quickly fail reads. The clock divider is computed from the current clock rate and not revisited. No buffered or interrupt path exists.

## Test and Build Signals
Build requires IIO, platform, clock, regulator, MMIO, and iopoll APIs. Runtime checks include successful regulator enable, valid clock divider, raw conversion on all channels, scale reporting from `vref`, and absence of "adc read timed out" warnings.
