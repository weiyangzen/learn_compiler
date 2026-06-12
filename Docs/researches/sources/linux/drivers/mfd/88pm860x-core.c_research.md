# Research: sources/linux/drivers/mfd/88pm860x-core.c

## Purpose
`88pm860x-core.c` is the core MFD driver for Marvell 88PM8606/88PM8607 PMICs. It detects the active chip and optional companion, manages a custom nested IRQ controller, registers regulator/backlight/LED/touch/onkey/codec/power/RTC child devices, and exports oscillator voting helpers for PM8606 reference-group control.

## Important APIs and Data Structures
- I2C binding is through `pm860x_driver`, `pm860x_probe()`, and `pm860x_remove()`.
- Child-device arrays include `bk_devs`, `led_devs`, `reg_devs`, `touch_devs`, `onkey_devs`, `codec_devs`, `power_devs`, and `rtc_devs`.
- IRQ state is described by `struct pm860x_irq_data pm860x_irqs[]` and `pm860x_irq_chip`.
- Exported oscillator APIs are `pm8606_osc_enable()` and `pm8606_osc_disable()`.
- Device initialization is split by chip role through `device_8606_init()`, `device_8607_init()`, and `pm860x_device_init()`.

## Control Flow
Probe obtains platform data or parses minimal device-tree data, allocates `struct pm860x_chip`, determines chip ID from the I2C address via `verify_addr()`, creates the primary regmap, and optionally creates a dummy companion I2C client/regmap from `companion_addr`.

`pm860x_device_init()` initializes the primary chip role and then the companion role if present. PM8607 initialization validates chip revision, records buck3 mode, selects PI2C mode, initializes interrupts, and adds regulator, RTC, onkey, touch, power, and codec children. PM8606 initialization sets up oscillator state and adds backlight and LED children. Remove frees IRQs, removes MFD children, exits the companion regmap, and unregisters the dummy companion.

## Dependencies
- `MFD_88PM860X` is a bool depending on built-in I2C and selecting regmap I2C and MFD core.
- Uses the register access helpers from `88pm860x-i2c.c`.
- Uses IRQ domains, threaded IRQs, regmap, platform data, optional OF parsing, regulator init data, and charger-manager descriptors.
- Child devices depend on separate 88pm860x function drivers.

## Integration Points
- `sources/linux/drivers/mfd/Makefile` builds a composite `88pm860x.o` from `88pm860x-core.o` and `88pm860x-i2c.o`.
- Registered from `subsys_initcall(pm860x_i2c_init)`.
- Device tree compatible is `marvell,88pm860x`; DT also supplies `marvell,88pm860x-slave-addr` and interrupt clear mode.
- The nested IRQ domain maps PM8607 child IRQ resources into MFD children.
- PM suspend/resume can enable wake on `chip->core_irq` when `wakeup_flag` is set.

## Risks
- The listed source contains an apparent duplicate `[PM8607_IRQ_CHG] = {` initializer, which is a build risk.
- `device_irq_init()` creates an IRQ domain but does not store the returned domain pointer; teardown only frees the parent IRQ, so descriptor/domain lifetime should be audited.
- Many `device_*_init()` functions log `mfd_add_devices()` failures but continue, so partial child registration is expected and may hide missing functionality.
- IRQ mask state is held in static cached arrays and global `pm860x_irqs[]`, which can be problematic with multiple devices.
- `pm860x_device_init()` returns 0 even when chip-specific initialization encountered errors internally.
- Companion-client setup mixes devm and manual `regmap_init_i2c()`/`regmap_exit()`, so error paths need careful validation.

## Test and Build Signals
- Build with `CONFIG_MFD_88PM860X=y`; the composite object must include both core and I2C helper files.
- Compile should catch the duplicate initializer if present in the active tree.
- Probe tests should cover PM8606-only, PM8607-only, and paired companion configurations, with child enumeration and IRQ delivery.
- Runtime tests should exercise oscillator vote reference counting, charger/battery IRQs, RTC/onkey wake, and suspend/resume wake handling.
