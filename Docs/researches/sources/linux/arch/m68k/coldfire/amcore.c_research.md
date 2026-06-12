# Research: sources/linux/arch/m68k/coldfire/amcore.c

## Purpose
This file registers AMCORE board peripherals that are not generic to the ColdFire SoC layer. It describes an optional DM9000 Ethernet device, NOR flash partitions, and a DS1338/DS1307-style RTC on I2C, then publishes them during early init.

## Important APIs/Data Structures
- `dm9000_resources[]` and `dm9000_platdata`: describe the external 32-bit DM9000 bus mapping and IRQ line.
- `flash_data`, `flash_resource`, and `flash_device`: publish the board's parallel flash as `physmap-flash`.
- `amcore_partitions[]`: static flash partition table.
- `rtc_device` and `amcore_i2c_info[]`: model the RTC as both a platform device and I2C-attached chip description.
- `init_amcore()`: `arch_initcall()` that registers all AMCORE-specific devices.
- `dm9000_pre_init()`: enables autovectoring for the DM9000 interrupt.

## Control Flow
Initialization starts in `init_amcore()`. If DM9000 support is enabled, it first calls `dm9000_pre_init()` to configure interrupt delivery. It then registers I2C board info for the RTC and bulk-registers the platform devices listed in `amcore_devices`.

## Dependencies
The file depends on ColdFire interrupt helpers such as `mcf_autovector()`, Linux platform-device and MTD registration APIs, and the DM9000 and DS1307-class driver interfaces identified by device names and platform data.

## Integration Points
This file sits on top of the generic ColdFire `device.c` infrastructure and only adds board-specific peripherals. The Ethernet device integrates with the `dm9000` driver, flash with `physmap-flash`, and the RTC with the `ds1338`/`rtc-ds1307` stack through registered I2C board info.

## Risks
The RTC is represented both as I2C board info and a platform device named `rtc-ds1307`, which is unusual and could confuse future maintainers about which path is authoritative. The DM9000 setup assumes fixed memory and IRQ wiring and does no runtime probing.

## Test/Build Signals
- Built when `CONFIG_AMCORE` selects this board file; the DM9000 pieces are further gated by `CONFIG_DM9000`.
- Expected runtime signals are successful `platform_add_devices()` registration and visible flash/RTC/DM9000 devices during boot.
- No self-tests exist; validation is device enumeration and working flash, network, and RTC drivers on AMCORE hardware.
