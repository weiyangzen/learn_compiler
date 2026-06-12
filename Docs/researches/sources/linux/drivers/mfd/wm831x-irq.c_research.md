# Research: sources/linux/drivers/mfd/wm831x-irq.c

## Purpose
This file implements the nested interrupt controller for WM831x PMICs. It maps the chip's primary and secondary interrupt status registers to Linux IRQs, handles mask synchronization, configures GPIO interrupt type metadata, and provides init/exit hooks used by the WM831x core.

## Important APIs/data structures
`struct wm831x_irq_data` records a primary interrupt bit, secondary register index, and secondary mask for each WM831x IRQ number. The static `wm831x_irqs[]` table covers thermal, GPIO, on-key, power, charger, RTC, touch, AUXADC, comparator, regulator, current-sink, and other events. The `wm831x_irq_chip` supplies `irq_bus_lock`, `irq_bus_sync_unlock`, `irq_disable`, `irq_enable`, and `irq_set_type`. Exported entry points are `wm831x_irq_init()` and `wm831x_irq_exit()`. An irqdomain maps hardware IRQ numbers to Linux virtual IRQs.

## Control flow
`wm831x_irq_init()` initializes the IRQ lock, masks all secondary interrupts in hardware and cache, optionally allocates legacy descriptors from platform `irq_base`, creates a legacy or linear irqdomain, configures the IRQ pin as CMOS or open-drain, stores the parent IRQ/domain, enables parent IRQ wake, requests the threaded parent IRQ if present, and unmasks top-level interrupts. Child IRQ enable/disable operations update cached masks under the bus lock; `wm831x_irq_sync_unlock()` writes changed masks and deferred GPIO type changes back to hardware. `wm831x_irq_thread()` reads `WM831X_SYSTEM_INTERRUPTS`, handles touch shortcuts, reads each needed secondary status register once, masks out disabled bits, acknowledges before nested handling, and calls `handle_nested_irq()` for each active mapped event. Level GPIO handling is emulated by repeatedly checking `WM831X_GPIO_LEVEL` while the requested level remains asserted.

## Dependencies
The file depends on Linux genirq, threaded IRQs, irqdomain, WM831x core/pdata/gpio/irq headers, and the core register helpers. It assumes `wm831x->irq_masks_cur`, `irq_masks_cache`, GPIO level/update arrays, and `irq_domain` storage from `struct wm831x`.

## Integration points
WM831x core calls `wm831x_irq_init()` before creating child devices, so child drivers can request their resource IRQs. `wm831x_auxadc_init()` depends on `wm831x_irq()` mappings from this layer. GPIO, RTC, charger, regulator, touch, and power child drivers receive IRQ resources that ultimately route through this nested controller.

## Risks
The IRQ descriptor table must match hardware bit layout exactly; a bad primary bit, register index, or mask routes events to the wrong child. The threaded handler acknowledges status before nested handling, which is appropriate for avoiding missed edge notifications but can complicate debugging if a child handler fails. The GPIO level emulation loops while the level remains active and can generate repeated nested IRQs if hardware stays asserted. `wm831x_irq_exit()` frees only the parent IRQ and does not explicitly remove the irqdomain, so lifetime expectations are tied to non-hotplug PMIC usage.

## Test/build signals
Build coverage requires genirq and irqdomain support with WM831x core. Runtime signals include successful irqdomain creation, parent threaded IRQ request, child IRQ requests from MFD devices, and correct delivery of charger/RTC/GPIO/AUXADC events. Useful negative signals are `"No interrupt specified - functionality limited"`, failed IRQ descriptor allocation, failed parent IRQ request, or repeated GPIO level IRQ storms.
