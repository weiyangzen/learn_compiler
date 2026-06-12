# Research: sources/linux/include/linux/platform_data/gpio-omap.h

## Purpose
This header defines OMAP GPIO register offsets, limits, and platform data. It abstracts differences among OMAP1 MPUIO, OMAP15xx/16xx/7xx, OMAP2+, and OMAP4 GPIO register layouts.

## Important APIs/data structures
- Many `OMAP*_GPIO_*` and `OMAP_MPUIO_*` constants define register offsets for data, direction, interrupt, wakeup, debounce, and control registers.
- `OMAP1_MPUIO_BASE`, `OMAP34XX_NR_GPIOS`, and `OMAP_MAX_GPIO_LINES` provide platform limits/addresses.
- `struct omap_gpio_reg_offs` collects per-bank register offsets plus `irqenable_inv` for layout-specific interrupt-enable polarity.
- `struct omap_gpio_platform_data` describes bank type, width, stride, debounce-clock requirement, context-loss behavior, MPUIO identity, non-wakeup GPIO mask, register-offset table, and context-loss callback.

## Control flow
The OMAP GPIO driver selects a register-offset table for a bank, uses pdata to determine width/stride/debounce/context behavior, maps GPIO operations to the correct registers, and uses the context-loss callback to restore state after power transitions.

## Dependencies
For non-assembler users the header includes I/O and platform-device definitions. The struct definitions are hidden from assembler with `#ifndef __ASSEMBLER__`.

## Integration points
OMAP platform setup, GPIO controller drivers, IRQ/wakeup handling, debounce-clock management, and power-management context restore integrate through this header.

## Risks
Register offsets vary by SoC generation; using the wrong table can write unrelated hardware registers. Context-loss and wakeup masks must match power-domain behavior. Assembly users only see constants, so C-only pdata cannot be relied on there.

## Test/build signals
Build signals include OMAP GPIO driver compilation for both C and assembly include contexts. Runtime tests should cover GPIO input/output, IRQ edge/level configuration, debounce, wakeup masks, and suspend/resume state restore.
