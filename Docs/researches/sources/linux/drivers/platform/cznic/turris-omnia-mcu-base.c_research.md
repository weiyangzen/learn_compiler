# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-base.c

## Purpose
This file is the core I2C driver for the Turris Omnia MCU. It provides the shared command transport, reads firmware features and board identity, exposes base sysfs attributes, and invokes registration for optional MCU subfeatures.

## Important APIs/Data Structures
The exported transport helper is `omnia_cmd_write_read`, which performs one I2C write and optional read transaction. The core state is `struct omnia_mcu`, allocated in probe and shared with feature modules. Sysfs attributes expose application/bootloader firmware hashes, feature bitmap, MCU type, reset selector, serial number, first MAC address, and board revision.

## Control Flow
Probe requires an IRQ, allocates `struct omnia_mcu`, reads the status word and feature bitmap, logs MCU type and firmware hashes, warns about missing features, optionally reads board info, then registers sys-off/wakeup, watchdog, GPIO, keyctl, and TRNG support in sequence.

Feature discovery first reads `OMNIA_CMD_GET_STATUS_WORD`. If firmware advertises feature reading, it tries a 32-bit `OMNIA_CMD_GET_FEATURES` response and falls back to 16-bit. Board info is read only when `OMNIA_FEAT_BOARD_INFO` is present. Sysfs visibility hides board info attributes when the feature is absent.

## Dependencies
The driver depends on I2C core, `linux/turris-omnia-mcu-interface.h` command helpers/constants, sysfs, unaligned helpers, and optional feature registration functions declared in `turris-omnia-mcu.h`.

## Integration Points
It binds to OF compatible `cznic,turris-omnia-mcu`. Optional feature files use the same `struct omnia_mcu` and command transport. Base sysfs groups are installed through `dev_groups`, along with optional GPIO and poweroff groups when compiled.

## Risks
Probe aborts if an IRQ is missing even if some base sysfs features could work. Feature detection must handle old firmware without `GET_FEATURES`; incorrect interpretation can hide or expose unsupported GPIOs and features. Registration order matters because keyctl and TRNG depend on GPIO IRQ mapping.

## Test/Build Signals
Build with feature combinations. Runtime tests should cover old and new firmware feature reads, 16-bit feature fallback, bootloader mode warning, board info parsing, sysfs visibility, missing IRQ failure, and failure propagation from each subfeature registration.
