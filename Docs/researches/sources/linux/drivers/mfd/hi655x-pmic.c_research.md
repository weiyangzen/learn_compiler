# Research: sources/linux/drivers/mfd/hi655x-pmic.c

## Purpose
This file is the MFD core for HiSilicon hi655x PMICs. It maps the PMIC MMIO register space, validates PMU version, clears local interrupt state, creates a regmap IRQ chip from a GPIO-backed IRQ, and registers powerkey, regulator, and clock child devices.

## Important APIs/Data Structures
- `hi655x_regmap_config` defines 32-bit bus addresses, `HI655X_STRIDE`, 8-bit values, and a bounded register window.
- `hi655x_irqs` and `hi655x_irq_chip` map thermal, voltage, power button, and reserved interrupt bits.
- `pwrkey_resources` names power key down, up, and hold-4s IRQ resources.
- `hi655x_pmic_devs` registers `hi65xx-powerkey`, `hi655x-regulator`, and `hi655x-clk`.
- `hi655x_local_irq_clear()` clears analog and PMIC IRQ status registers before enabling IRQ handling.

## Control Flow
Probe allocates `struct hi655x_pmic`, maps MMIO, initializes regmap, reads and validates PMU version, clears IRQ status, obtains optional `pmic` GPIO, converts it to an IRQ, and adds a regmap IRQ chip with low-triggered no-suspend flags. It then registers child devices using the regmap IRQ domain. Remove deletes the regmap IRQ chip and MFD children.

## Dependencies
- Platform MMIO resources, GPIO descriptors, regmap MMIO clock helper, regmap-irq, MFD core, and `linux/mfd/hi655x-pmic.h`.

## Integration Points
- Device tree compatible `hisilicon,hi655x-pmic`.
- Child powerkey resources are resolved through the regmap IRQ domain.
- Regulator and clock children share the parent regmap and PMIC version state.

## Risks
- `devm_gpiod_get_optional()` can return NULL, but `gpiod_to_irq()` is still used; valid hardware descriptions should provide the PMIC GPIO.
- Unsupported PMU versions abort probe even if some functions might work.
- Manual IRQ clearing before registration can drop stale events.

## Test/Build Signals
- Build signal is platform driver `hi655x-pmic`.
- Runtime should not warn about unsupported PMU version or fail GPIO IRQ conversion.
- Powerkey press/release/hold, regulator registration, and clock child operation validate integration.
