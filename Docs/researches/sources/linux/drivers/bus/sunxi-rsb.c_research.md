# Research: sources/linux/drivers/bus/sunxi-rsb.c

## Purpose

This file implements the Allwinner Reduced Serial Bus (RSB) controller core and its custom child-device bus. It initializes the RSB controller, assigns runtime addresses to supported slave hardware addresses, provides synchronized read/write and regmap accessors, registers child `sunxi-rsb` devices, and manages controller PM and interrupt-driven transfer completion.

## Important APIs/Data Structures

- `struct sunxi_rsb` is the controller state: device pointer, register base, clock/reset handles, completion, mutex, transfer status, and target bus frequency.
- `struct sunxi_rsb_device` and `struct sunxi_rsb_driver` are consumed indirectly through the custom `sunxi_rsb_bus` type defined in this file.
- Core transfer helpers are `_sunxi_rsb_run_xfer()`, `sunxi_rsb_read()`, and `sunxi_rsb_write()`.
- Regmap integration is exposed through `__devm_regmap_init_sunxi_rsb()`, which builds a `regmap_bus` on top of the controller read/write helpers.
- Device-enumeration helpers include `sunxi_rsb_device_create()`, `sunxi_rsb_device_unregister()`, `of_rsb_register_devices()`, and the hardcoded `sunxi_rsb_addr_maps[]`.

## Control Flow

- Module init first registers the custom `sunxi_rsb_bus`, then the platform driver.
- Probe validates the requested `clock-frequency`, allocates controller state, maps registers, gets IRQ/clock/reset resources, initializes the completion and mutex, requests the IRQ, and runs `sunxi_rsb_hw_init()`.
- `sunxi_rsb_hw_init()` enables the parent clock, deasserts reset, soft-resets the controller, computes clock divider and SDA delay values, and programs the RSB clock-control register.
- Probe then sends the device-mode initialization sequence with `sunxi_rsb_init_device_mode()`, enables runtime PM with autosuspend, and calls `of_rsb_register_devices()`.
- `of_rsb_register_devices()` first iterates all child nodes to assign runtime addresses using the `RSB_CMD_STRA` command and the fixed hardware-address mapping table, then iterates again to instantiate child devices on the custom bus.
- Runtime reads/writes take a PM reference, lock the controller, program address/data/command registers, wait for completion or poll in atomic context, decode transfer status, and then drop the PM reference.
- Remove unregisters all child devices, disables runtime PM, and shuts the hardware down through `sunxi_rsb_hw_exit()`.

## Dependencies

- Clock, reset, IRQ, completion, mutex, and runtime PM subsystems.
- OF matching, child enumeration, and IRQ/clock default helpers.
- Regmap for consumer-facing register access over the RSB transport.
- Public RSB types from `<linux/sunxi-rsb.h>`.

## Integration Points

- Child PMIC and companion drivers register as `sunxi_rsb_driver`s on the custom bus rather than as ordinary I2C/SMBus devices.
- Consumers that want regmap access can call the exported `__devm_regmap_init_sunxi_rsb()` helper.
- Device tree child nodes provide hardware addresses in `reg`, which this driver converts to one of the small set of valid runtime addresses before child creation.

## Risks

- Runtime-address assignment is based on a hardcoded hardware-address map and the explicit assumption that no re-assignment is supported. Unsupported devices will simply never be addressable.
- The bus is not SMBus-compatible despite the similar transfer model; treating it like a generic SMBus/I2C bus would be architecturally wrong.
- Transfer completion can be waited on either by IRQ or by polling in atomic context; both paths must stay behaviorally aligned.
- Unknown or malformed child nodes are skipped rather than failing the entire bus, which can hide partial enumeration problems.

## Test/Build Signals

- Build signal: module init must register both the custom `bus_type` and the platform driver successfully.
- Runtime signal: probe should log the effective RSB frequency and create child devices for known hardware addresses.
- Functional signal: regmap-backed read/write users exercise the exported RSB transport APIs and PM/locking path.
- Failure signal: transfer errors distinguish timeout, bus busy, slave NACK, and data-parity/data-transfer problems via specific errno returns and debug logs.
