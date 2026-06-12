# Research: sources/linux/drivers/gpio/gpio-grgpio.c

## Purpose
Aeroflex Gaisler GRGPIO driver for GRLIB GPIO cores, with generic GPIO operations and optional mapping from GPIO lines to one of several underlying hardware IRQs.

## Important APIs and Data Structures
`struct grgpio_priv` embeds `gpio_generic_chip`, MMIO registers, shadow interrupt mask, IRQ domain, and arrays of underlying IRQs (`grgpio_uirq`) and logical line IRQs (`grgpio_lirq`). The `irqmap` OF property maps each GPIO line to an underlying IRQ index or disables IRQ support for that line.

## Control Flow
Probe maps MMIO, initializes a big-endian generic GPIO chip, reads initial interrupt mask shadow, determines `ngpio` from `nbits`, and if `irqmap` exists creates a linear IRQ domain and records line-to-parent mappings. `to_irq` creates mappings only for lines with valid indexes. Mapping a child IRQ requests the underlying IRQ on first use via refcount. The underlying IRQ handler scans all GPIO lines whose logical mapping matches the current parent IRQ and whose mask bit is enabled, then calls each child IRQ handler.

## Dependencies
Depends on OF properties, platform IRQs, GPIO generic, irqdomain, spinlocks, and big-endian register access.

## Integration Points
OF matches by names `GAISLER_GPIO` and `01_01a`. The `irqmap` and platform IRQ resources define interrupt topology.

## Risks
`irqmap` size check compares byte size from `of_get_property()` directly against `ngpio`, so interpretation depends on DT property sizing. Lines with invalid parent IRQ resources silently continue without IRQ functionality. IRQ dispatch scans all lines for each parent IRQ, which is simple but O(ngpio).

## Test and Build Signals
Build requires OF, irqdomain, and GPIO generic support. Runtime tests should cover no-IRQ mode, `nbits` defaults and limits, `irqmap` entries with negative indexes, shared parent IRQ refcounting, mask/unmask, and trigger programming.
