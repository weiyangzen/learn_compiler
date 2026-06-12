# Research: sources/linux/drivers/i2c/i2c-core.h

## Purpose

This internal header declares shared I2C core interfaces used across the split core files. It exposes board-info state, address and IRQ helpers, adapter lock/suspend helpers, ACPI and OF registration hooks, and optional SMBus alert setup.

## Important APIs/Data Structures

- `struct i2c_devinfo` stores predeclared board information linked by bus number.
- `__i2c_board_lock`, `__i2c_board_list`, and `__i2c_first_dynamic_bus_num` are shared board-info globals.
- `i2c_check_7bit_addr_validity_strict` and `i2c_dev_irq_from_resources` are core helper declarations implemented in `i2c-core-base.c`.
- `i2c_in_atomic_xfer_mode`, `__i2c_lock_bus_helper`, and `__i2c_check_suspended` are inline helpers used by I2C and SMBus transfer paths.
- ACPI declarations cover device registration, IRQ extraction, reconfiguration notifier, and optional opregion handlers.
- OF declarations cover device registration, OF match fallback, and the OF reconfiguration notifier.
- `i2c_setup_smbus_alert` is declared or stubbed depending on `CONFIG_I2C_SMBUS`.

## Control Flow

- Transfer callers first use `__i2c_lock_bus_helper`; it tries a nonblocking segment lock in late atomic contexts and otherwise takes the segment lock normally.
- `__i2c_check_suspended` rejects transfers on suspended adapters and logs the warning only once per suspend episode through adapter locked flags.
- Feature-specific hooks compile to empty stubs when ACPI, ACPI opregion, OF, or SMBus support is disabled.
- Initialization code in `i2c-core-base.c` uses the notifier declarations to register OF/ACPI dynamic reconfiguration handlers.

## Dependencies

- Kernel Kconfig and rwsem support.
- Public I2C types such as `struct i2c_adapter`, `struct i2c_board_info`, and `struct i2c_client`.
- System state, preemption, IRQ state, and adapter locked-flag bits for transfer-context checks.
- Optional ACPI, OF, and SMBus configuration blocks.

## Integration Points

- `i2c-core-base.c`, `i2c-core-of.c`, `i2c-core-slave.c`, and `i2c-core-smbus.c` use this file to share internal contracts without exporting everything publicly.
- Bus drivers indirectly rely on the lock and suspend helpers through public transfer APIs.
- `i2c-dev.c` and notifier users depend on the public bus/device types defined by core files, while this header keeps firmware registration hooks private to the core.

## Risks

- The atomic-transfer helper is intentionally narrow; using it for ordinary driver logic would bypass normal sleeping lock behavior and can fail with `-EAGAIN`.
- Suspended-adapter detection depends on `adap->locked_flags`; transfer paths that bypass these helpers can miss shutdown protection.
- Configuration stubs return success or no-op behavior, so feature absence may be silent unless callers account for it.
- Board-info globals are restricted to I2C core components; external users should not rely on them.

## Test/Build Signals

- Build signal: the same header must compile under combinations of `CONFIG_ACPI`, `CONFIG_ACPI_I2C_OPREGION`, `CONFIG_OF`, and `CONFIG_I2C_SMBUS`.
- Runtime signal: suspended transfers warn once and return `-ESHUTDOWN`.
- Atomic-context signal: late poweroff paths warn if no atomic transfer handler exists and return `-EAGAIN` if the segment lock cannot be acquired.
