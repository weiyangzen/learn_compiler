# Research: sources/linux/drivers/i2c/busses/i2c-gpio.c

## Purpose

`i2c-gpio.c` provides a platform-independent bit-banged I2C adapter using GPIO descriptors for SDA and SCL. It delegates actual bit-level protocol sequencing to `i2c-algo-bit` and focuses on GPIO acquisition, adapter registration, firmware/platform configuration, and optional debugfs fault injection.

## Important APIs and Data Structures

- `struct i2c_gpio_private_data` stores the SDA/SCL descriptors, `struct i2c_adapter`, `struct i2c_algo_bit_data`, platform data, and optional fault-injector state.
- `i2c_gpio_setsda_val()`, `i2c_gpio_setscl_val()`, `i2c_gpio_getsda()`, and `i2c_gpio_getscl()` are the callback surface consumed by `i2c-algo-bit`.
- `i2c_gpio_platform_data` carries delay, timeout, open-drain, output-only, and no-pullup policy from firmware or legacy platform data.
- With `CONFIG_I2C_GPIO_FAULT_INJECTOR`, debugfs attributes can drive wires directly, inject incomplete transfers, force arbitration loss, or induce a panic after SCL activity.

## Control Flow

Probe reads firmware properties when a fwnode exists, otherwise copies legacy platform data if present. It requests SDA and SCL descriptors by named GPIO first and by index as fallback, choosing open-drain descriptor flags unless firmware says the line is externally configured or lacks a pullup. The driver then fills `i2c_algo_bit_data`, including optional SCL/SDA read callbacks unless the lines are output-only, computes default timing, fills the adapter, and registers it with `i2c_bit_add_numbered_bus()`.

Transfers are handled by the generic bit-banging algorithm through the callbacks. Removal only unregisters the adapter; devm-managed GPIO and memory resources are released by the device core. Fault-injection paths lock the root adapter before manipulating pins to avoid racing normal transfers.

## Dependencies

The driver depends on `GPIOLIB` or `COMPILE_TEST`, selects `I2C_ALGOBIT`, and uses GPIO consumer descriptors, firmware property APIs, platform device APIs, debugfs, completions, and IRQ helpers for optional fault injection. It registers early via `subsys_initcall()` so GPIO-backed buses are available for early consumers.

## Integration Points

It matches OF compatible `"i2c-gpio"`, ACPI ID `"LOON0005"`, and platform alias `"platform:i2c-gpio"`. The adapter carries the firmware node, uses `I2C_CLASS_HWMON`, and exposes a normal I2C bus to clients. Debugfs files are created under the adapter debugfs directory when fault injection is enabled.

## Risks

Timing accuracy depends heavily on GPIO latency; the driver warns when GPIOs may sleep and only marks atomic operation possible for non-sleeping GPIOs. Output-only SCL disables clock stretching and can violate I2C semantics. Open-drain configuration is split between firmware flags and descriptor flags, so bad firmware can damage bus behavior. Fault-injection debugfs files are intentionally unsafe and must remain a debug-only feature.

## Test and Build Signals

Build signals are `CONFIG_I2C_GPIO` and optional `CONFIG_I2C_GPIO_FAULT_INJECTOR`. Runtime checks include adapter registration from DT/ACPI/platform data, SCL/SDA high-idle levels, successful read/write and clock-stretch cases when SCL input is available, and output-only behavior on boards that require it. Fault-injector builds should verify debugfs wire controls and incomplete-transfer paths without modifying the normal transfer behavior when the option is disabled.
