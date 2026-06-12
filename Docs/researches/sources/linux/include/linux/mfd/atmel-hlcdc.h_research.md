# Research: sources/linux/include/linux/mfd/atmel-hlcdc.h

## Purpose
This header defines the shared MFD interface for Atmel HLCDC/XLCDC display controller blocks. It provides register offsets, bit masks for display configuration, clocks, interrupts, layer status, and the common state shared by HLCDC subdevices.

## Important APIs/data structures
- Register macros describe configuration registers, enable/disable/status/interrupt registers, and XLCDC attribute update register.
- Bit masks cover signal polarity, dither, display delay, mode selection, pixel pipeline, clock source/divider/gating, component enable bits, frame/disable/fifo interrupts, and layer status.
- `struct atmel_hlcdc` stores the shared regmap, LVDS PLL clock, peripheral/system/slow clocks, and parent IRQ.

## Control flow
No executable control flow is present. The MFD core initializes `struct atmel_hlcdc`, child display/PWM/layer drivers use the shared regmap and clocks, and interrupt handlers inspect status bits such as start-of-frame, sync disable, FIFO error, and layer status.

## Dependencies
The header includes `<linux/clk.h>` and `<linux/regmap.h>`, and uses `BIT()`/`GENMASK()` macros. It depends on clock framework, regmap, and display/PWM child drivers.

## Integration points
DRM or framebuffer components consume signal and layer status bits. PWM/backlight code may use clock/PWM-related masks. MFD probe code shares the `atmel_hlcdc` struct through platform data or driver data.

## Risks
`ATMEL_HLCDC_SIG_CFG` uses `LCDCFG(5)`, but this header defines `ATMEL_HLCDC_CFG(i)` rather than `LCDCFG`; consumers must ensure the expected alias exists or this macro will fail when used. Clock divider macro `ATMEL_HLCDC_CLKDIV(div)` assumes valid hardware divider inputs and does no range checking.

## Test/build signals
Compile HLCDC MFD and child display/PWM drivers. Runtime checks should confirm clock acquisition/enabling, regmap access to enable/status/interrupt registers, interrupt delivery, and correct layer status reporting on supported Atmel/XLCDC hardware.
