# Research: sources/linux/drivers/input/touchscreen/ti_am335x_tsc.c

## Purpose
`ti_am335x_tsc.c` drives the touchscreen portion of the TI AM335x TSC/ADC MFD. It configures ADC steps for 4-, 5-, or 8-wire resistive panels, reads averaged coordinates and pressure from FIFO0, reports single-touch input, and participates in wakeup from pen events.

## Important APIs/Data Structures
`struct titsc` stores input, parent `ti_tscadc_dev`, IRQ, wire count, X-plate resistance, pen state, coordinate readout count, wire configuration, pin bit masks, step mask, and charge delay. `titsc_config_wires()` decodes the `ti,wire-config` property into analog input and pin bit settings. `titsc_step_config()` programs the shared TSCADC step sequencer and caches the TSC step mask with the MFD helper. `titsc_read_coordinates()` reads Y, Z1, Z2, and X samples, averaging or sorting/dropping extremes depending on readout count.

## Control Flow
Probe obtains the parent MFD via `ti_tscadc_dev_get()`, allocates state/input, parses device tree, requests the shared IRQ, enables wakeup, clears/enables touch IRQs, configures wires and steps, sets FIFO threshold, configures input axes, registers input, and stores platform data. The IRQ handler processes hardware pen, pen-up, end-of-sequence, and FIFO0 threshold bits. For FIFO0 threshold, it reads coordinates, computes pressure from X, Z1, Z2, and plate resistance, reports touch if pressure is within range, clears IRQ bits, and restores sequencer cache after EOS. Suspend enables hardware-pen wake IRQs if wake-capable; resume clears wake state and reprograms steps/FIFO threshold.

## Dependencies
The driver depends on the TI AM335x TSCADC MFD, MMIO access through the parent base, shared IRQs, OF properties, input core, sort helper, wake IRQ APIs, and PM wakeup management.

## Integration Points
It registers as platform driver `TI-am335x-tsc` for OF compatible `ti,am3359-tsc`. It coordinates with the ADC side of the MFD by using FIFO0 and sequencer step masks while leaving FIFO1 to ADC users. Device tree provides `ti,wires`, `ti,x-plate-resistance`, `ti,coordinate-readouts` or legacy misspelled `ti,coordiante-readouts`, `ti,charge-delay`, and `ti,wire-config`.

## Risks
The pressure formula uses `z1 - z2`; if hardware ordering differs or values are noisy, pressure can underflow before range filtering. Shared IRQ and sequencer state require careful coordination with ADC users. Device-tree wire configuration is heavily validated but wrong analog line mapping will produce bad coordinates. Manual allocation/free paths are less devm-managed than newer drivers, so error and remove paths need attention. The legacy misspelled property is still accepted with a warning.

## Test/Build Signals
Build with TI AM335x TSCADC MFD, touchscreen driver, OF, wake IRQ, and PM. Runtime tests should cover 4/5/8-wire configurations, coordinate-readout bounds and averaging behavior, FIFO0-only IRQ handling when ADC is active, pen-up wake behavior, suspend/resume reconfiguration, and remove clearing sequencer steps.
