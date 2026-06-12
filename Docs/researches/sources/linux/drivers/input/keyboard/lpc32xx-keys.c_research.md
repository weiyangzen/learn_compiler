# Research: sources/linux/drivers/input/keyboard/lpc32xx-keys.c

## Purpose
NXP LPC32xx SoC key-scan interface driver for square key matrices from 1x1 through 8x8.

## Important APIs and Data Structures
`struct lpc32xx_kscan_drv` stores input, clock, MMIO base, matrix size, debounce and scan delays, row shift, keymap, and last key states. Register macros describe debounce, state, IRQ, scan control, fast test, matrix dimension, and data registers.

## Control Flow
Probe parses device tree matrix properties and requires equal rows/columns, allocates keymap/input, maps registers, gets the clock, programs debounce/scan/dimension registers, requests IRQ, and registers input. Open enables the clock and clears IRQ. The IRQ reads each column's data register, diffs against `lastkeystates`, emits scan/key events for changed bits, clears IRQ, and syncs. Close clears IRQ and disables the clock.

## Dependencies
Depends on platform resources, OF properties `nxp,debounce-delay-ms` and `nxp,scan-delay-ms`, clock framework, MMIO access, input matrix helpers, and PM sleep operations.

## Integration Points
Platform driver `lpc32xx_keys`, compatible `nxp,lpc3220-key`. Input keymap comes from standard matrix keymap properties.

## Risks
Only square matrices are accepted. Delay properties are used as raw register values despite names ending in milliseconds. Suspend/resume only gates the clock when the input device is enabled.

## Test and Build Signals
Test signals include DT parse failures for nonsquare or missing timing, register programming, IRQ-driven `MSC_SCAN` events, and clock enable/disable across open/close and suspend/resume.
