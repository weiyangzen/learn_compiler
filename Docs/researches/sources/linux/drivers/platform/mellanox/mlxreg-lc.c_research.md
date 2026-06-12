# Research: sources/linux/drivers/platform/mellanox/mlxreg-lc.c

## Purpose
`mlxreg-lc.c` implements a platform driver for NVIDIA line cards. It creates the line-card I2C client and regmap, validates the card type, registers mux, register-I/O, and LED child devices, creates static auxiliary/main-power I2C devices, and reacts to parent hotplug notifications to power, enable, or disable the card.

## Important APIs and Data Structures
- The platform driver is named `mlxreg-lc` and consumes `struct mlxreg_core_data` supplied by a parent hotplug/platform driver.
- `struct mlxreg_lc` stores parent regmap, line-card regmap children, mux platform data, static I2C device lists, notifier state, and line-card state bits.
- `mlxreg_lc_regmap_conf` defines a 16-bit register, 8-bit value regmap and the readable/writeable/volatile offsets for the card CPLD/FPGA space.
- `mlxreg_lc_mux_data`, `mlxreg_lc_chan`, and `mlxreg_lc_mux_brdinfo` describe the card-local I2C mux channels.
- `mlxreg_lc_io_data[]` exposes CPLD/FPGA version, part numbers, reset causes, field-upgrade controls, QSFP power, write-protect, burn-enable bits, max power, and config through `mlxreg-io`.
- `mlxreg_lc_event_handler()` is the notifier callback for synchronization, power, ready, and thermal events.
- `mlxreg_lc_completion_notify()` is the mux completion callback that receives created adapters and instantiates static devices.

## Control Flow
- Probe allocates state, installs the parent hotplug notifier callback, gets the target I2C adapter, creates the line-card I2C client, initializes and syncs the regmap, obtains the parent regmap from board-info platform data, then calls `mlxreg_lc_config_init()`.
- Config init reads the card type from the config register, selects SN4800-C16 data, registers the `i2c-mux-mlxcpld` child with completion notification, registers `mlxreg-io`, and registers `leds-mlxreg`.
- When mux adapters are ready, completion notification updates auxiliary and main-power device adapter numbers, creates auxiliary-power EEPROM devices, detects current power/sync state from parent registers, creates main-power devices if powered, powers on if synchronized but not powered, and marks the card initialized.
- Parent hotplug events call `mlxreg_lc_event_handler()`, which updates state and sequences power-on/off, main-power device creation/destruction, card enable/disable, and thermal poweroff.
- Remove clears initialization, unregisters callbacks, destroys main and auxiliary static devices, unregisters children, removes the I2C client, and drops adapter references.

## Dependencies
- Uses I2C, regmap, platform-device child registration, MLX CPLD mux platform data, Mellanox `mlxreg` platform data, LED child driver, and generic `mlxreg-io`.
- Depends on parent platform data to provide power, enable, sync registers, slot number, masks, notifier storage, and parent regmap.
- Depends on `i2c-mux-mlxcpld` to create the child adapters and invoke completion notification.

## Integration Points
- Created and removed by hotplug events from a parent system driver.
- Registers `mlxreg-io` and `leds-mlxreg` children to expose line-card management attributes and LEDs.
- Registers an I2C mux so EEPROM, power-monitor, ADC, and controller devices under the line card can be created on card-local buses.
- The parent hotplug notifier controls card lifecycle state.

## Risks
- The config type read appears to read `MLXREG_LC_REG_CONFIG_OFFSET` twice rather than offset plus one; this could mis-detect multi-byte config values unless hardware mirrors data.
- State transitions combine asynchronous parent events and mux completion; ordering bugs can create devices before power is stable or leave the card enabled when prerequisites are missing.
- Static I2C device creation must be unwound carefully on partial failure to avoid leaked clients.
- The notifier pointer is modified during probe/remove; parent hotplug code must not call it after removal begins.
- Shared static platform data receives regmap pointers and callback pointers, so multiple cards may need careful per-instance handling.

## Test and Build Signals
- Build requires I2C, regmap, platform device support, MLX CPLD mux data, `mlxreg-io`, and LED support.
- Probe success should create the line-card I2C client, sync regmap, register the mux, IO, and LED children, and later create static I2C clients after mux completion.
- Runtime tests should cover insertion/removal, synchronized-before-powered and powered-before-synchronized event order, ready and thermal events, and cleanup after probe failure.
- Sysfs checks should read line-card version/config attributes and LED controls through child drivers.
