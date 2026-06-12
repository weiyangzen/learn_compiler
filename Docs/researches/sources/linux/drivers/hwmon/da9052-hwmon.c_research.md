# Research: sources/linux/drivers/hwmon/da9052-hwmon.c

## Purpose
This platform hwmon driver exposes ADC, battery, charger, junction temperature, backup battery, and optional touchscreen-interface ADC channels from the Dialog DA9052 PMIC MFD.

## Important APIs and Data Structures
`struct da9052_hwmon` stores the parent DA9052 pointer, a hwmon mutex, TSI-as-ADC configuration, TSI reference voltage, and a TSI completion. Static `input_names[]` maps DA9052 ADC indices to labels. Conversion helpers translate raw ADC readings to millivolts, milliamps, or milli-Celsius.

Important functions are the per-channel show callbacks, `da9052_request_tsi_read()`, `da9052_get_tsi_result()`, `__da9052_read_tsi()`, `da9052_channel_is_visible()`, `da9052_hwmon_probe()`, and `da9052_tsi_datardy_irq()`.

## Control Flow
Probe allocates state, stores parent DA9052 drvdata, initializes locks/completion, checks parent property `dlg,tsi-as-adc`, and if enabled reads/enables the `tsiref` regulator, validates its voltage, disables touchscreen features, sets ADC sampling mode, and requests the TSIREADY IRQ. It then registers a `da9052` hwmon device with a static attribute group.

Channel show callbacks perform direct DA9052 register reads or manual ADC reads, then scale values. VDDOUT temporarily enables automatic VDD measurement under `hwmon_lock`. TSI reads issue a manual TSI conversion under the parent AUXADC lock, wait for conversion completion, block-read result registers to keep MSB/LSB coherent, and scale by `tsiref_mv`.

## Dependencies
The driver depends on DA9052 MFD register/ADC/IRQ helpers, platform device binding, hwmon sysfs helpers, regulator framework for `tsiref` when TSI ADC mode is enabled, completions, and parent device properties.

## Integration Points
It is a child platform driver named `da9052-hwmon` with alias `platform:da9052-hwmon`. It registers classic hwmon attributes for voltage inputs, current, battery temperature, junction temperature, and labels. TSI ADC attributes are hidden unless the parent firmware property enables that mode.

## Risks
TSI ADC mode changes touchscreen control registers and depends on a valid reference voltage. IRQ cleanup is manual in remove and on registration failure. Some direct register reads are not protected by `hwmon_lock`, relying on lower-level DA9052 serialization. Temperature and voltage formulas are fixed to DA9052 datasheet assumptions.

The local source has a duplicated `int tjunc;` declaration in `da9052_tjunc_show()`, which is a compile-risk signal.

## Test/Build Signals
Build should cover DA9052 MFD headers, regulator APIs, hwmon sysfs helpers, and IRQ callbacks. Runtime tests should check property-controlled TSI visibility, TSIREF voltage bounds, TSIREADY timeout behavior, VDDOUT enable/disable balancing, ADC scaling, label correctness, and IRQ freeing on remove.
