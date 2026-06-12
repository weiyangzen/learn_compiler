# Research: sources/linux/drivers/gpio/gpio-pca953x.c

## Purpose
This I2C GPIO expander driver supports a broad PCA953x/PCA957x/PCAL/TCA6418-compatible family from 4 to 40 GPIOs. It provides GPIO operations, optional pull configuration, optional interrupt handling, regulator power management, reset GPIO handling, and suspend/resume register-cache restore.

## Important APIs/Data Structures
`struct pca953x_chip` stores I2C/regmap state, gpiochip, driver data flags, regulator, register layout, address recalculation hook, register validation hook, and IRQ bitmaps when `CONFIG_GPIO_PCA953X_IRQ` is enabled. `struct pca953x_reg_config` abstracts direction/output/input/invert register bases. Driver data flags encode GPIO count and variant capabilities such as `PCA_INT`, `PCA_PCAL`, `PCA953X_TYPE`, `PCA957X_TYPE`, `PCAL653X_TYPE`, and `TCA6418_TYPE`.

## Control Flow
Probe allocates state, handles platform data or optional reset GPIO, enables `vcc`, configures gpiochip callbacks, selects auto-increment regmap when needed, chooses address/check functions, initializes cached registers by variant, sets up IRQ support, then registers the gpiochip. GPIO operations translate offsets to variant-specific registers and use a mutex around regmap access. Suspend switches regmap to cache-only and may disable the regulator; resume re-enables power and syncs direction/output before the rest of the cache.

## Dependencies
The driver depends on I2C, regmap, optional regulators, optional ACPI/DMI IRQ quirks, GPIO consumer reset handling, pinconf generic bias parameters, and the GPIO/IRQ subsystems.

## Integration Points
It matches large I2C, OF, and ACPI ID tables. PCAL devices expose pull-up/down and latch/interrupt-mask registers. TCA6418 has unique register order, inverted direction logic, and reversed bit order in the first bank. PCAL6534 uses a distinct compact address layout.

## Risks
Variant address calculation is the main correctness risk. IRQ detection combines previous input state, current input state, optional PCAL interrupt status, masks, levels, and edge bitmaps; regressions can cause missed or spurious nested IRQs. Regmap locking is disabled, so the driver's `i2c_lock` must wrap hardware/cache access correctly. Suspend/resume ordering is important to avoid glitches.

## Test/Build Signals
Build should cover both IRQ and non-IRQ configurations. Runtime tests should include representative PCA953x, PCA957x, PCAL, PCAL6534, and TCA6418 devices; single and bulk GPIO access; pull config on PCAL; threaded IRQ handling; wakeup-path suspend; regulator off/on; and ACPI Galileo IRQ quirk behavior if applicable.
