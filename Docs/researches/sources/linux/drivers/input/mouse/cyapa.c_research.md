# Research: sources/linux/drivers/input/mouse/cyapa.c

## Purpose
`cyapa.c` is the core Cypress APA I2C/SMBus trackpad driver. It handles bus access, generation detection, input-device creation, IRQ routing, power management, sysfs controls, firmware update orchestration, and the I2C driver lifecycle while delegating generation-specific protocol work to `cyapa_gen3`, `cyapa_gen5`, and `cyapa_gen6` ops.

## Important APIs/Data Structures
- `struct cyapa` from `cyapa.h` is the central device state.
- `struct cyapa_dev_ops` callbacks drive generation-specific state parsing, firmware update, IRQ handling, calibration, baseline, power mode, and proximity behavior.
- `cyapa_i2c_read()`, `cyapa_i2c_write()`, `cyapa_read_block()`, and related exported helpers provide bus access for generation modules.
- `cyapa_initialize()`, `cyapa_detect()`, and `cyapa_reinitialize()` establish or recover device state.
- Sysfs attributes expose firmware version, product ID, firmware update, baseline, calibration, mode, and power scan-rate controls.
- `cyapa_driver` is the `i2c_driver` registered by `module_i2c_driver()`.

## Control Flow
Probe verifies adapter capabilities, confirms a device at the address, allocates `struct cyapa`, enables the `vcc` regulator, initializes generation command state, detects the trackpad state and generation, prepares wake/runtime PM controls, requests a threaded falling-edge IRQ, disables IRQ until open, and creates an input device if operational. Opening powers the device active, enables IRQ, and starts runtime PM; closing disables IRQ and powers down when idle.

IRQ handling first lets command-response handlers consume interrupts, then reports touch data through the generation-specific IRQ handler when operational. Errors or non-operational states trigger serialized reinitialization. Firmware sysfs writes unregister the input device, load firmware, run bootloader/update callbacks, and redetect. Suspend/resume and runtime PM call generation-specific power-mode callbacks.

## Dependencies
The file depends on I2C/SMBus APIs, the input MT subsystem, threaded IRQs, regulators, firmware loading, runtime/system PM, ACPI/OF matching, sysfs attributes, mutexes, and the declarations in `cyapa.h`. It is part of the composite `cyapatp` object with generation-specific files.

## Integration Points
Hardware binding occurs through I2C IDs, ACPI IDs `CYAP0000` to `CYAP0002`, and OF compatible `cypress,cyapa`. Generation-specific modules integrate through `cyapa_gen3_ops`, `cyapa_gen5_ops`, and `cyapa_gen6_ops`. User-space integration is through the input device and sysfs attributes. The regulator framework supplies `vcc`.

## Risks
State transitions span bootloader, application, suspend, runtime suspend, and firmware update paths, making locking and PM ordering critical. IRQs can represent command responses or input reports, so incorrect sorting can lose data. Firmware update runs long operations and temporarily unregisters input, so recovery after failure is important. SMBus fallback behavior differs from full I2C.

## Test/Build Signals
Build signal is successful `CONFIG_MOUSE_CYAPA` compilation and linking of `cyapa.o` with generation objects. Runtime signals include device detection, correct generation and mode sysfs output, input MT slot registration with expected dimensions, IRQ-driven reports, suspend/runtime PM scan-rate behavior, baseline/calibration sysfs success, and firmware update recovery or clear error logs.
