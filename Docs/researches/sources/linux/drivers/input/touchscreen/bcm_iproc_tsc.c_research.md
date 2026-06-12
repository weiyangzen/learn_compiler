# Research: sources/linux/drivers/input/touchscreen/bcm_iproc_tsc.c

## Purpose
`bcm_iproc_tsc.c` is a platform driver for the Broadcom iProc memory-mapped touchscreen controller. It configures controller timing through a syscon regmap, reads FIFO coordinate samples on interrupts, and reports single-touch resistive input events.

## Important APIs/Data Structures
`struct tsc_param` contains scan period, debounce, settling and touch timeouts, averaging, FIFO threshold, axis maxima/fuzz, and inversion flags. `struct iproc_ts_priv` stores the platform device, input device, syscon regmap, clock, current pen status, and active configuration. Register offset and bit macros define controller, interrupt, FIFO, analog, and power fields.

The driver uses `syscon_regmap_lookup_by_phandle()`, regmap read/write/update APIs, `devm_clk_get()`, platform IRQ lookup, shared IRQ registration, input open/close callbacks, and OF property parsing.

## Control Flow
Probe allocates state, gets the syscon regmap from `ts_syscon`, gets the `tsc_clk`, parses optional OF configuration with range checks and defaults, allocates/configures the input device, requests the platform IRQ with `IRQF_SHARED`, and registers input. Opening the input device enables the clock, unmasks pen/FIFO interrupts, writes FIFO threshold and timing registers, clears pending status, powers/enables the controller, and dumps registers at debug level. Closing masks only touchscreen interrupt bits, powers down the touchscreen portion, and disables the clock.

The IRQ handler reads and masks interrupt status, clears write-one-to-clear bits, reports BTN_TOUCH on pen status changes, drains `fifo_threshold` FIFO entries, ignores invalid coordinates, extracts the top 12 bits from each 16-bit coordinate, applies optional inversion, reports ABS_X/ABS_Y, and syncs if anything changed.

## Dependencies
This file depends on platform bus, OF, syscon/regmap, clock framework, input, IRQ, and MMIO-controller firmware description. It expects the touchscreen controller registers to be reachable via a separate syscon provider.

## Integration Points
The OF compatible is `"brcm,iproc-touchscreen"`, with a `ts_syscon` phandle and `tsc_clk` clock. Input is named `iproc-ts` and uses `BUS_HOST`. Configuration properties include legacy timing names such as `scanning_period`, `debounce_timeout`, `settling_timeout`, `touch_timeout`, `average_data`, `fifo_threshold`, plus common touchscreen size/fuzz/inversion names.

## Risks
The interrupt mask register is shared with ADC/flextimer blocks, so close only clears touchscreen bits; broad writes could break sibling functions. Coordinate inversion subtracts from configured maxima, so bad touchscreen-size properties can report negative-looking wrapped values. The driver has no explicit PM ops; lifecycle is driven by input open/close. FIFO threshold controls how many samples are read per interrupt and must match hardware configuration.

## Test/Build Signals
Build with platform, regmap/syscon, clk, OF, and input support. Runtime checks include successful `ts_syscon` lookup, clock enable/disable, register programming on open, IRQ delivery for pen and FIFO status, invalid-coordinate filtering, axis inversion/fuzz behavior, and no disruption of other interrupt-mask users in the shared syscon.
