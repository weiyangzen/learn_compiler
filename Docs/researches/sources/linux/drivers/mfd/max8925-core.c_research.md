# Research: sources/linux/drivers/mfd/max8925-core.c

## Purpose
This file is the bus-independent MFD core for the Maxim MAX8925 PMIC. It describes child devices for regulators, RTC, onkey, backlight, charger/power, and touchscreen support, initializes chip-wide features, and implements nested interrupt demultiplexing for the PMIC, RTC, ADC, and touchscreen interrupt sources.

## Important APIs and Data Structures
The primary exported lifecycle APIs are `max8925_device_init()` and `max8925_device_exit()`, called by the I2C transport driver. Static `mfd_cell` arrays such as `reg_devs`, `rtc_devs`, `onkey_devs`, `bk_devs`, `power_devs`, and `touch_devs` define child platform devices and their resources. `struct max8925_irq_data` maps each logical MAX8925 IRQ to a status register, mask register, bit offset, component flags, and a touchscreen-only marker. `max8925_irq_chip` exposes bus lock, sync unlock, enable, and disable hooks to the IRQ subsystem, while `max8925_irq_domain_ops` maps hardware IRQ numbers into nested Linux IRQs.

## Control Flow
Initialization starts in `max8925_device_init()`, which calls `max8925_irq_init()`, optionally enables ADC scheduling for power or touch functions, enables Momentary Power Loss handling, and registers child devices with `mfd_add_devices()`. `max8925_irq_init()` clears pending status registers, masks sources, allocates legacy IRQ descriptors, creates an IRQ domain, and requests threaded handlers for the core IRQ and optional touchscreen IRQ. Runtime IRQ flow enters `max8925_irq()` or `max8925_tsc_irq()`, reads grouped status registers, and calls `handle_nested_irq()` for enabled bits. Mask changes are accumulated in `max8925_irqs[].enable` and flushed to hardware in `max8925_irq_sync_unlock()`.

## Dependencies
The file depends on `linux/mfd/max8925.h` for register and IRQ definitions, the MFD core, IRQ domain APIs, regulator platform data, and the I2C access helpers implemented in `max8925-i2c.c` (`max8925_reg_read()`, `max8925_reg_write()`, `max8925_set_bits()`).

## Integration Points
It is integrated by `max8925-i2c.c`, which allocates `struct max8925_chip` and dummy I2C clients for RTC and ADC. Child drivers bind to names such as `max8925-regulator`, `max8925-rtc`, `max8925-onkey`, `max8925-backlight`, `max8925-power`, and `max8925-touch`. IRQ resources are passed either through the PMIC nested `irq_base` or the separate touchscreen IRQ.

## Risks
The IRQ mask cache variables inside `max8925_irq_sync_unlock()` are static, so multiple device instances would share cache state. `max8925_irq_init()` does not unwind allocated descriptors or requested core IRQ if later touchscreen setup partly fails. The ADC reference wait loop polls without timeout. `init_regulator()` mutates the static `reg_devs` array, which is another multi-instance hazard. Return values from `max8925_irq_init()` are ignored by `max8925_device_init()`.

## Test and Build Signals
Useful build coverage is `CONFIG_MFD_MAX8925` with dependent regulator, RTC, input/onkey, power, backlight, and touchscreen drivers enabled. Runtime signals include successful creation of MAX8925 child devices, correct nested IRQ delivery for onkey/RTC/charger events, and suspend/resume wake behavior via the parent I2C driver.
