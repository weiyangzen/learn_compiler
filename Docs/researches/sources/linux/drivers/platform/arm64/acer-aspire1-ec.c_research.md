# Research: sources/linux/drivers/platform/arm64/acer-aspire1-ec.c

## Purpose
This file implements an I2C embedded-controller driver for the Snapdragon-based Acer Aspire 1. It exposes EC-backed battery and AC power supplies, a lid switch input device, a USB-C DisplayPort HPD bridge, and an `fn_lock` sysfs attribute.

## Important APIs/Data Structures
`struct aspire_ec` stores the I2C client, registered power supplies, input device, DRM bridge, and HPD work item. Packed static/dynamic battery structs model EC fuel-gauge blocks. Important callbacks include `aspire_ec_irq_handler()`, `aspire_ec_bat_psy_get_property()`, `aspire_ec_adp_psy_get_property()`, `aspire_ec_bridge_hpd_enable()`, and `aspire_ec_probe()`.

## Control Flow
Probe allocates the EC object through `devm_drm_bridge_alloc()`, registers battery and AC `power_supply` devices, registers a lid-switch `input_dev`, programs EC keyboard-mode RAM bits, optionally registers a DRM bridge if a `connector` child node exists, then requests a threaded IRQ. The IRQ handler reads `ASPIRE_EC_EVENT`, handles watchdog, lid, fuel-gauge, HPD, backlight, and unknown events. Battery properties are fetched from EC static and dynamic fuel-gauge blocks on demand. Resume reads the lid status RAM register and reports it.

## Dependencies
The driver depends on I2C SMBus helpers, input, power_supply, DRM bridge, firmware nodes, and OF/I2C matching. Its Kconfig also requires DRM, POWER_SUPPLY, INPUT, and I2C.

## Integration Points
The OF compatible is `acer,aspire1-ec`; the I2C id is `aspire1-ec`. It integrates with the kernel power_supply class, input switch reporting (`SW_LID`), sysfs device groups, and Type-C/DRM bridge HPD notification.

## Risks
`aspire_ec_ram_read()` and write helpers ignore SMBus return codes and always return 0, so property reads may consume stale or invalid data without propagating I/O errors. Capacity divides by `capacity_full` without guarding against zero. The HPD bridge work reads EC state asynchronously and assumes the bridge remains configured while work runs.

## Test/Build Signals
Build is controlled by `CONFIG_EC_ACER_ASPIRE1`. Runtime signals include successful power supply registration, lid events from IRQ and resume, `fn_lock` read/write behavior, and HPD notifications when a connector child node is present.
