# Research: sources/linux/drivers/misc/lis3lv02d/lis3lv02d.c

## Purpose

This file is the shared core for ST LIS3LV02D-family accelerometers. It detects sensor variants, reads and scales axis data, manages power/context state, creates faux-device sysfs attributes, registers an input joystick device, and optionally exposes a `/dev/freefall` misc device driven by sensor interrupts.

## Important APIs/Data Structures

- Global `struct lis3lv02d lis3_dev` is exported for bus glue drivers to fill with transport callbacks and platform data.
- Exported core APIs include `lis3lv02d_init_device()`, `lis3lv02d_joystick_enable()`, `lis3lv02d_joystick_disable()`, `lis3lv02d_poweron()`, `lis3lv02d_poweroff()`, `lis3lv02d_remove_fs()`, and `lis3lv02d_init_dt()`.
- Variant-specific helpers choose read width, scale, power-on delay, ODR tables, register save lists, and max values from `WHO_AM_I`.
- `lis3lv02d_get_xyz()` reads raw hardware data through transport callbacks, applies scale and axis remapping, and returns logical X/Y/Z values.
- Sysfs attributes `selftest`, `position`, and `rate` are attached to a faux device.
- `lis3lv02d_misc_fops` implements the freefall interrupt-count character device when an IRQ is available.

## Control Flow

- `lis3lv02d_init_device()` reads `WHO_AM_I`, configures variant parameters, allocates register cache, creates sysfs, powers the device on, enables runtime PM, registers the input device, applies platform data and interrupt config, requests IRQs, and registers `/dev/freefall` if possible.
- Power on calls the transport `init()` callback, sets boot/block-data-update bits where platform data is present, waits based on selected ODR, and restores saved register context after regulator-controlled power cycles.
- Power off saves configured registers when regulator control exists, writes `CTRL_REG1` to stop axes, and disables regulators through the transport callback.
- Input open/close acquires/releases runtime PM; polling reads position and reports ABS_X/Y/Z.
- Interrupt handlers wake misc-device readers and optionally run threaded handlers for click/data-ready/freefall behavior on 8-bit devices.
- Sysfs reads briefly wake the device, schedule delayed runtime suspend, and read self-test, position, or ODR state.

## Dependencies

- Input subsystem, miscdevice, faux device infrastructure, runtime PM, interrupts, wait queues, fasync, OF parsing, regulator support through transport callbacks, and the register definitions in `lis3lv02d.h`.
- Transport drivers must provide `read`, `write`, `init`, optional `blkread`, optional `reg_ctrl`, `bus_priv`, IRQ, axis mapping, and platform data before calling core init.

## Integration Points

- I2C and SPI glue drivers populate `lis3_dev` and call `lis3lv02d_init_device()`.
- Userspace reads `/sys/devices/faux/lis3lv02d/{selftest,position,rate}`, consumes the input device, and optionally reads/polls `/dev/freefall`.
- Device tree and platform data configure axes, click detection, wakeup thresholds, IRQ routing, default ODR, and self-test limits.

## Risks

- The exported global `lis3_dev` makes the design effectively single-instance; multiple devices or multiple transports can overwrite shared state.
- Interrupt and sysfs paths share transport access and are serialized by `lis3->mutex` in some but not all helper flows.
- Platform-data compatibility logic uses historical inverted high-pass semantics and duration offsets, so cleanup can break old board files.
- Runtime PM and sysfs delayed suspend interact with removal; `lis3lv02d_remove_fs()` uses barriers and explicit poweroff to avoid leaving hardware on.
- The source snapshot contains a duplicated comment opener near the register-save list, which should be watched in build validation.

## Test/Build Signals

- Build signal: common core links and exports symbols consumed by I2C/SPI modules.
- Probe signal: logs the detected sensor precision/type and creates the faux sysfs device.
- Runtime signal: `position` returns changing axis triples, `rate` shows and accepts supported ODR values, and input events report ABS axes.
- Interrupt signal: `/dev/freefall` appears when an IRQ is provided and poll/read/fasync wake after interrupt count increments.
