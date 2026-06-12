# Research: sources/linux/drivers/mfd/atmel-hlcdc.c

## Purpose
Implements the MFD parent for Atmel/Microchip HLCDC/XLCDC display blocks. It provides a synchronized MMIO regmap and registers PWM and display-controller children.

## Important APIs/Data Structures
- `struct atmel_hlcdc_regmap` wraps raw MMIO base and device pointer for custom regmap callbacks.
- `atmel_hlcdc_cells[]` creates `atmel-hlcdc-pwm` and `atmel-hlcdc-dc` children with OF compatibles.
- `regmap_atmel_hlcdc_reg_write()` waits for clock-domain synchronization before writes to low control registers.
- `atmel_hlcdc_regmap_config` defines a 32-bit stride-4 fast regmap across the 0x4000 register window.

## Control Flow
Probe allocates regmap context and shared `struct atmel_hlcdc`, maps registers, gets the IRQ, acquires required clocks, creates a custom regmap, stores parent data, and registers child devices. For the primary LCD clock it prefers `sys_clk` and falls back to `lvds_pll_clk`.

## Dependencies
Depends on platform resources, regmap custom callbacks, MFD core, clock framework, IRQ resource lookup, and HLCDC register definitions.

## Integration Points
PWM and display-controller children share the parent `struct atmel_hlcdc`, IRQ, clocks, and regmap. The custom regmap hides synchronization polling details from children.

## Risks
Writes to registers at or below `ATMEL_HLCDC_DIS` can timeout if the hardware never clears `ATMEL_HLCDC_SIP`. Clock naming differs across SoCs and display interfaces, so probe must handle `sys_clk` versus `lvds_pll_clk`. Child drivers depend on the shared regmap semantics.

## Test/Build Signals
Build with HLCDC MFD, PWM, and DRM/display children. Runtime checks include clock acquisition combinations, child creation, display register writes without sync timeouts, and IRQ availability.
