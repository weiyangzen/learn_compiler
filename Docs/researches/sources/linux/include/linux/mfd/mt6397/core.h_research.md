# Research: sources/linux/include/linux/mfd/mt6397/core.h

## Purpose

This header defines the shared MediaTek PMIC MFD core interface used by MT6397-family chips and related PMICs. It provides chip IDs, legacy MT6397 IRQ numbers, the central `mt6397_chip` state container, and IRQ initialization entry points.

## Important APIs/Data Structures

`enum chip_id` assigns numeric PMIC identifiers for MT6323, MT6328, MT6331, MT6332, MT6357, MT6358, MT6359, MT6366, MT6391, and MT6397. `enum mt6397_irq_numbers` defines MT6397 hardware IRQ IDs for speaker, battery, fuel gauge, watchdog, keys, thermal, charger, LDO, accessory, audio, RTC, HDMI, and regulator events.

`struct mt6397_chip` is the core MFD state. It stores the device pointer, shared regmap, power-management notifier, parent IRQ, IRQ domain, IRQ lock, wake and mask caches, interrupt control/status register arrays, chip ID, and variant-specific `irq_data`. The public functions are `mt6358_irq_init(struct mt6397_chip *chip)` and `mt6397_irq_init(struct mt6397_chip *chip)`.

## Control Flow

The core MFD driver fills `struct mt6397_chip` during probe, identifies the chip, initializes regmap-backed child devices, and calls the appropriate IRQ initializer. IRQ flow is mediated through the stored IRQ domain, mask caches, interrupt control/status registers, and `irqlock`. Power-management flow can use `pm_nb` and `wake_mask` to preserve wake-capable interrupt state across suspend and resume.

## Dependencies

The header includes `<linux/mutex.h>` and `<linux/notifier.h>`, while it relies on forward declarations from other kernel headers for `struct device`, `struct regmap`, and `struct irq_domain` through normal include context. Users need Linux IRQ domain, regmap, notifier, mutex, and device infrastructure.

## Integration Points

This is the integration hub for MediaTek PMIC MFD children. Register-map headers for MT6357, MT6358, MT6359, MT6359P, and MT6397 define the offsets, while this core state carries the regmap and IRQ domain used by child drivers. The `chip_id` enum connects detected hardware to variant-specific register maps and IRQ data. The IRQ init declarations are used by the MFD parent to install an interrupt domain before child devices request interrupts.

## Risks

The `mt6397_chip` structure is shared across subsystems, so changes to mask arrays, register arrays, or `irq_data` interpretation can break multiple PMIC variants. The fixed three-entry interrupt arrays reflect MT6397-era layout and may not describe newer PMICs without variant data. Misidentifying `chip_id` can select the wrong register map or IRQ topology. Locking mistakes around `irqlock` and cached masks can cause lost interrupts or wake failures.

## Test/Build Signals

Build signals include successful compilation of the MediaTek PMIC MFD driver and all child drivers including this header. Runtime signals include correct chip ID detection, IRQ domain creation, child-device probing, proper interrupt mask caching, and wake behavior across suspend/resume. Variant tests should cover both `mt6397_irq_init` and MT6358-family IRQ initialization paths.
