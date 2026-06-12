# Research: sources/linux/drivers/mfd/wm8350-irq.c

## Purpose
This file implements nested interrupt handling for WM8350-family PMICs. It translates the chip's system interrupt and secondary status registers into Linux IRQ descriptors that child platform drivers can request.

## Important APIs/data structures
`struct wm8350_irq_data` maps a child IRQ to a primary bit, secondary register offset, secondary mask, and an unused-looking `primary_only` marker for table entries. `wm8350_irqs[]` covers over-current, under-voltage, charger, RTC, current sink, system, auxiliary ADC, GPIO, comparator, and regulator-related events. `wm8350_irq_chip` provides mask update operations to genirq. Public functions are `wm8350_irq_init()` and `wm8350_irq_exit()`.

## Control flow
`wm8350_irq_init()` exits early if no parent IRQ exists. Otherwise it masks top-level interrupts, masks all secondary interrupt sources and caches the actual mask registers, initializes locking, allocates a contiguous descriptor range using optional platform `irq_base`, configures IRQ polarity from `pdata->irq_high`, sets up each nested IRQ descriptor with `handle_edge_irq`, requests the threaded parent IRQ, and unmasks top-level interrupts. The threaded handler reads `WM8350_SYSTEM_INTERRUPTS` filtered by the system mask, returns `IRQ_NONE` if no unmasked primary bit is active, lazily reads secondary status registers only for active primary groups, filters by cached masks, and calls `handle_nested_irq()` for active child bits.

## Dependencies
The file depends on Linux genirq/threaded IRQ APIs, WM8350 core register helpers, platform data, and WM8350 subsystem headers. It relies on `wm8350->irq_masks`, `wm8350->irq_lock`, `wm8350->chip_irq`, and `wm8350->irq_base` fields managed by the core state object.

## Integration points
`wm8350_device_init()` calls `wm8350_irq_init()` before requesting the AUXADC nested IRQ and registering children. Child drivers receive IRQ numbers as `wm8350->irq_base + logical_irq`. Platform data can request an IRQ base and active-high parent IRQ polarity.

## Risks
If IRQ descriptor allocation fails, the function warns and returns success with no nested IRQ support, so later functionality can be silently reduced. `wm8350_irq_exit()` always calls `free_irq(wm8350->chip_irq, wm8350)`, which is risky if initialization returned early with no parent IRQ or if parent IRQ request failed. The handler assumes clear-on-read interrupt status behavior and does not explicitly acknowledge secondary status registers. The `primary_only` field appears in table data but is not used by the handler, so any event requiring special primary-only handling would need code changes.

## Test/build signals
Build coverage requires genirq and WM8350 core. Runtime signals include successful IRQ descriptor allocation, correct parent IRQ polarity programming, child IRQ delivery for charger/RTC/GPIO/AUXADC/comparator events, and no spurious `IRQ_NONE` behavior during real interrupts. Testing should cover both no-IRQ configurations and active-high versus active-low parent IRQ boards.
