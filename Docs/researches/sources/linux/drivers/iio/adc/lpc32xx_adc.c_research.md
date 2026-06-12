# Research: sources/linux/drivers/iio/adc/lpc32xx_adc.c

## Purpose
This driver supports the LPC32xx three-channel 10-bit ADC as an IIO direct-mode voltage device. It uses interrupt completion for single conversions and optionally exposes scale if a `vref` regulator is available.

## Important APIs and Data Structures
`struct lpc32xx_adc_state` stores MMIO base, clock, completion, optional regulator, mutex, and cached conversion value. Two channel arrays are provided: one without scale and one with shared scale info when `vref` is present.

## Control Flow
Probe maps the ADC registers, obtains the clock and IRQ, requests the ISR, tries to get `vref`, selects the channel table accordingly, initializes completion and mutex, and registers IIO. Raw reads lock, prepare and enable the clock, program select bits with internal/reference constants plus channel address, strobe conversion, wait for ISR completion, disable the clock, and return the cached value. The ISR reads and masks the 10-bit value register and completes the read.

## Dependencies
The code depends on platform MMIO/IRQ resources, clocks, optional regulator support, IIO core, completions, mutexes, and raw MMIO accessors.

## Integration Points
OF compatible is `nxp,lpc3220-adc`; driver name is `lpc32xx-adc`. If `vref` is absent, the driver still registers raw channels but omits scale support.

## Risks
`wait_for_completion()` has no timeout, so a lost interrupt can block a raw read indefinitely. Completion is not reinitialized before each conversion, so stale completion state may allow immediate return after the first conversion unless completion consumption semantics line up. Optional regulator absence changes the IIO ABI by removing scale info.

## Test and Build Signals
Build requires IIO, clock, completion, regulator, and platform IRQ support. Runtime tests should verify raw reads complete through IRQ, clock enable/disable per read, behavior without `vref`, scale with `vref`, and no stuck reads on interrupt failure.
