# Research: sources/linux/drivers/mfd/da9063-irq.c

## Purpose
This file provides regmap-based interrupt support for DA9063 and DA9063L PMICs. It maps event registers A-D into Linux IRQs and selects the correct interrupt set for the full or lite PMIC variant.

## Important APIs/Data Structures
- `da9063_irqs` includes full DA9063 events such as onkey, alarm, tick, ADC ready, wake, thermal, regulator, voltage warning, and GPIO0-GPIO15.
- `da9063l_irqs` omits events not present on DA9063L, notably RTC alarm/tick.
- `da9063_irq_chip` and `da9063l_irq_chip` provide status, mask, ack bases, four event registers, and `init_ack_masked`.
- `da9063_irq_init()` is the exported initialization entry used by the core.

## Control Flow
Core initialization calls `da9063_irq_init()`. The function rejects devices without `chip_irq`, selects the full or lite regmap IRQ chip based on `da9063->type`, and registers it with `devm_regmap_add_irq_chip()` using low-triggered, shared, oneshot flags. The resulting `regmap_irq` data is stored in `da9063->regmap_irq`.

## Dependencies
- Regmap IRQ, Linux interrupt APIs, and DA9063 core/register definitions.
- `struct da9063` fields populated by the I2C and core drivers.

## Integration Points
- `da9063-core.c` queries the IRQ base from `da9063->regmap_irq` and passes it to `devm_mfd_add_devices()`.
- Child drivers receive logical IRQ resources named by the core cell tables.
- Parent IRQ configuration comes from the I2C client/device tree.

## Risks
- Missing parent IRQ fails the whole DA9063 MFD initialization.
- Full and lite interrupt arrays intentionally differ; using the wrong PMIC type can expose nonexistent IRQs or hide valid ones.
- The parent IRQ is hard-coded as low, shared, oneshot; board descriptions must be consistent.

## Test/Build Signals
- Build should resolve `da9063_irq_init()` from the core.
- Runtime failure appears as `No IRQ configured` or `Failed to reguest IRQ`.
- Behavioral tests should trigger onkey, ADC-ready/hwmon, regulator, and GPIO events; RTC IRQs apply only to DA9063.
