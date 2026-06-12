# Research: sources/linux/drivers/rtc/rtc-gamecube.c

## Purpose
This file implements an RTC driver for Nintendo GameCube, Wii, and Wii U hardware using the MX23L4005 RTC/SRAM accessed through the EXI bus. Wall time is derived from the hardware counter plus a bias value stored in SRAM.

## Important APIs and Data Structures
- `struct priv` stores the custom regmap, EXI MMIO base, and RTC bias.
- `exi_read()` and `exi_write()` implement 32-bit EXI register transactions for use as a `regmap_bus`.
- `gamecube_rtc_ops` provides `.read_time`, `.set_time`, and `.ioctl`.
- `gamecube_rtc_read_offset_from_sram()` obtains the SRAM bias, temporarily unlocking SRAM protection on Wii/Wii U style hardware.

## Control Flow
Probe maps the EXI MMIO resource, creates a regmap over the custom EXI bus, reads the RTC bias from SRAM, stores state, allocates the RTC, sets range to `0..U32_MAX`, assigns ops, and registers the RTC. Reads fetch `RTC_COUNTER`, add `rtc_bias`, and convert to calendar time. Sets subtract the bias and write the counter. `RTC_VL_READ` reads control flags and maps unstable power/low battery into RTC voltage-low flags.

## Dependencies
The driver depends on platform and OF infrastructure, big-endian MMIO access, regmap with custom bus callbacks, RTC core, user-copy for ioctl, and optional OF lookup of SRAM protection nodes.

## Integration Points
It binds to `nintendo,latte-exi`, `nintendo,hollywood-exi`, and `nintendo,flipper-exi`. It assumes exclusive ownership of EXI channel 0 device 1. User space gets RTC time and voltage-low status; persistent bias management is expected from bootloader/platform conventions.

## Risks
The driver assumes no other EXI bus users. EXI transactions spin waiting for interrupt-set bits without timeout. Wii U bias handling depends on bootloader-populated SRAM because Linux does not read `/config/rtc.xml`. `devm_rtc_register_device(rtc)` return value is ignored in probe. Writes can only adjust the counter, not persistently modify the bias on all consoles.

## Test/Build Signals
Build with GameCube RTC support, OF address support, and regmap. Runtime checks should confirm EXI regmap reads, bias retrieval on each supported compatible, voltage-low ioctl mapping, set/read with nonzero bias, and absence of hangs in EXI spin loops.
