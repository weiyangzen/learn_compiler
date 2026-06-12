# Research: sources/linux/drivers/mfd/mt6358-irq.c

## Purpose
This file implements interrupt support for newer MediaTek PMIC variants handled by the MT6397 MFD core, including MT6357, MT6358/MT6366, and MT6359. It demultiplexes top-level interrupt groups into nested IRQs.

## Important APIs and Data Structures
Variant arrays `mt6357_ints[]`, `mt6358_ints[]`, and `mt6359_ints[]` describe top interrupt groups using macros from chip headers. `struct pmic_irq_data` instances define group counts, total PMIC IRQs, top status registers, and runtime enable/cache arrays. `mt6358_irq_chip` provides enable/disable and bus sync hooks. The public entry point is `mt6358_irq_init()`.

## Control Flow
`mt6358_irq_init()` selects variant IRQ data by `chip->chip_id`, allocates enable/cache arrays, disables all group interrupt enable registers, creates a linear IRQ domain, requests the parent threaded IRQ, and enables wake. Child IRQ enable/disable only toggles software state; `pmic_irq_sync_unlock()` computes the group/register/bit for changed IRQs and writes enable bits through regmap. The parent handler reads the top status register, walks asserted top groups, calls `mt6358_irq_sp_handler()` for each, reads group status registers, dispatches nested IRQs, and writes status back to ack.

## Dependencies
The file depends on MediaTek PMIC register/core headers, regmap, IRQ domain APIs, and the `struct mt6397_chip` allocated by `mt6397-core.c`.

## Integration Points
`mt6397-core.c` selects this IRQ initializer for MT6357, MT6358, MT6366, and MT6359 core data. MFD child resources use the IRQ domain returned in `chip->irq_domain`.

## Risks
The global static `pmic_irq_data` objects receive per-device `enable_hwirq` and `cache_hwirq` pointers, making multiple instances of the same PMIC type unsafe. Return values from initialization-time `regmap_write()` calls are ignored. `enable_irq_wake()` is not checked. The handler acks after dispatch, so repeated level status may retrigger if children do not handle underlying causes.

## Test and Build Signals
Build with MT6397 MFD and selected MT635x headers. Runtime validation includes power/home key interrupts, RTC or charger interrupts from child resources, top-group demux, and suspend wake behavior.
