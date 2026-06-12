# Research: sources/linux/drivers/input/misc/drv260x.c

## Purpose

This file implements the TI DRV2604/DRV2605 haptics family driver. It exposes a memless `FF_RUMBLE` input device, configures actuator mode and library selection from firmware properties, optionally calibrates ERM/LRA actuators, and drives real-time playback magnitude over I2C.

## Important APIs/Data Structures

`struct drv260x_data` stores input, I2C client, regmap, work item, optional enable GPIO, `vbat` regulator, current magnitude, actuator mode, library, and voltage settings. The file defines register maps and bit fields for mode, library selection, feedback, audio-to-haptics, control, GO, and calibration registers.

Important functions include `drv260x_calculate_voltage()`, `drv260x_init()`, `drv260x_worker()`, `drv260x_haptics_play()`, and PM callbacks. The driver uses `device_property_read_u32()`, `devm_regulator_get()`, `devm_gpiod_get_optional()`, `devm_regmap_init_i2c()`, `regmap_register_patch()`, `input_ff_create_memless()`, and `devm_add_action_or_reset()`.

## Control Flow

Probe validates required `mode` and `library-sel` properties and rejects LRA/ERM library mismatches. It computes rated and overdrive voltage register values from optional millivolt properties, enables the regulator, registers a cleanup action, obtains an optional enable GPIO default-high, creates the input FF device, creates the regmap, initializes/calibrates the chip, and registers input.

During initialization, rated and overdrive voltages are written first. LRA and ERM modes apply calibration register patches, set library where appropriate, set GO, and poll until GO clears or a five-second timeout expires. The no-calibration/default path applies LRA init registers and returns without GO.

The play callback scales strong or weak rumble magnitude from 16-bit to 8-bit, stores it, and schedules work. The worker enables the GPIO, waits 250 us, writes real-time playback mode, and writes magnitude. Close cancels work, enters standby, and disables the GPIO. Suspend/resume coordinate standby, GPIO, and regulator state while holding the input device mutex.

## Dependencies

The driver depends on I2C, regmap, regulators, optional GPIO descriptors, input force-feedback, ACPI/OF matching, and `dt-bindings/input/ti-drv260x.h` for mode and library constants.

## Integration Points

Supported I2C IDs and OF compatibles cover `drv2604`, `drv2604l`, `drv2605`, and `drv2605l`; ACPI matching includes `DRV2604`. Firmware must provide valid `mode` and `library-sel`, and may provide `vib-rated-mv`, `vib-overdrive-mv`, `vbat`, and `enable`. Userspace sees `drv260x:haptics` with `FF_RUMBLE`.

## Risks

Invalid firmware properties prevent probe. Calibration failure or GO timeout makes the device unusable. The worker always writes real-time playback and does not explicitly clear magnitude on zero beyond writing zero. Optional enable GPIO uses non-sleeping `gpiod_set_value()`, so descriptor context matters. Suspend disables regulator only for enabled input devices.

## Test/Build Signals

Build coverage requires the TI DT binding header, I2C, regmap, regulator, GPIO, and FF input support. Runtime validation should include property validation, calibration completion, input FF registration, magnitude scaling behavior, GPIO/regulator state transitions, standby on close, and suspend/resume recovery.
