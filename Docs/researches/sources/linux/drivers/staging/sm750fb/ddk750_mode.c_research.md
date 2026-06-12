# Research: sources/linux/drivers/staging/sm750fb/ddk750_mode.c

## Purpose
`ddk750_mode.c` programs SM750 display timing registers and pixel PLLs for primary and secondary outputs. It translates a `struct mode_parameter` into horizontal/vertical timing registers, sync polarity bits, display control bits, and chip-specific SM750LE clock-selection adjustments.

## Important APIs/Data Structures
- `display_control_adjust_SM750LE()` handles SM750LE-specific CRT auto-centering and fixed pixel-clock selection.
- `program_mode_registers()` writes timing and control registers for `SECONDARY_PLL` or `PRIMARY_PLL`.
- `ddk750_set_mode_timing()` is the public entry point that calculates PLL values and programs mode registers.
- `struct mode_parameter` from `ddk750_mode.h` carries totals, display ends, sync start/width/height, polarities, pixel clock, and refresh metadata.
- `struct pll_value` from `ddk750_chip.h` carries calculated PLL fields.

## Control Flow
`ddk750_set_mode_timing()` initializes a PLL descriptor with `DEFAULT_INPUT_CLOCK` and the requested clock target, asks `sm750_calc_pll_value()` to fill the PLL fields for the requested pixel clock, performs an SM750LE VGA I/O mode setup when needed, then calls `program_mode_registers()`.

For `SECONDARY_PLL`, the code writes `CRT_PLL_CTRL`, CRT horizontal/vertical timing registers, sync registers, and `CRT_DISPLAY_CTRL`. For SM750LE, it additionally selects one of several predefined clocks based on resolution and writes CRT auto-centering registers. For `PRIMARY_PLL`, it writes `PANEL_PLL_CTRL`, panel timing/sync registers, computes display control polarity/clock phase bits, and repeatedly writes `PANEL_DISPLAY_CTRL` until non-reserved bits match or a 1000-iteration cap is reached.

## Dependencies
The file depends on `ddk750_reg.h` register definitions, `ddk750_mode.h` for mode structures, and `ddk750_chip.h` for chip type and PLL helpers. SM750LE paths use legacy port I/O through `outb_p()`.

## Integration Points
Higher-level framebuffer mode-setting code passes panel or CRT mode parameters into `ddk750_set_mode_timing()`. PLL calculation/formatting is shared with `ddk750_chip.c`. Display routing in `ddk750_display.c` should be applied consistently with the primary or secondary clock path programmed here.

## Risks
- Timing fields are written as `value - 1`; zero or invalid mode fields can underflow into large register values.
- SM750LE supports a limited fixed clock set selected by resolution; unsupported modes default to a VGA clock.
- The secondary path does not cap write retries because it does not verify register programming the same way as the panel path.
- Pixel-clock calculation is integer-based and may choose an approximate PLL value.

## Test/Build Signals
- Build coverage should catch register macro and enum drift.
- Mode tests should cover primary and secondary outputs, common SM750LE resolutions, and unsupported SM750LE resolutions.
- Hardware tests should verify sync polarity, active resolution, and pixel clock against the requested mode.
- Invalid mode validation should occur before calling this layer, especially for zero totals or sync positions.
