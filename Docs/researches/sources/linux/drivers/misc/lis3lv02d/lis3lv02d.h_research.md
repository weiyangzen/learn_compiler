# Research: sources/linux/drivers/misc/lis3lv02d/lis3lv02d.h

## Purpose

This header defines the shared LIS3LV02D-family accelerometer register map, variant IDs, control/status bitfields, axis conversion type, core device structure, and exported core APIs used by the I2C and SPI transport drivers.

## Important APIs/Data Structures

- Register enums cover common LIS3 registers, LIS302D click/freefall registers, and LIS3LV02D direction/freefall registers.
- `enum lis3_who_am_i` identifies supported sensor families such as 12-bit LIS3LV02D, 8-bit LIS302D-style devices, 3DC, and LIS331DLH.
- Control/status enums define bit masks for power, axes, ODR, boot, BDU, high-pass filters, freefall, direction detection, and click sources.
- `union axis_conversion` maps hardware axes to logical axes with sign inversion support.
- `struct lis3lv02d` is the central core object containing transport callbacks, sensor parameters, input/misc/faux devices, regulators, interrupt state, platform data, runtime PM device, mutex, and optional OF node.
- Exported prototypes declare the core lifecycle, joystick, power, sysfs removal, and DT parsing APIs.

## Control Flow

- Transport drivers fill `struct lis3lv02d` fields from this header before invoking `lis3lv02d_init_device()`.
- The core reads `WHO_AM_I`, picks variant behavior, then uses the callback pointers declared here for all bus access.
- Platform data from `<linux/lis3lv02d.h>` and optional DT parsing populate interrupt, axis, click, wakeup, and self-test configuration fields.

## Dependencies

- Includes faux device, input, regulator, miscdevice, and public LIS3 platform-data headers.
- The structure layout is shared across `lis3lv02d.c`, `lis3lv02d_i2c.c`, and `lis3lv02d_spi.c`.

## Integration Points

- Bus glue integrates by setting `bus_priv`, `init`, `read`, `write`, optional `blkread`, optional `reg_ctrl`, `irq`, `ac`, `pdata`, and `pm_dev`.
- Userspace-facing core devices are referenced through `idev`, `fdev`, and `miscdev`.
- `extern struct lis3lv02d lis3_dev` exposes the singleton core instance.

## Risks

- The singleton declaration encourages shared mutable state across transports and prevents straightforward multi-instance support.
- Callback contracts are implicit; a missing `read`/`write`/`init` pointer will fail at runtime rather than compile time.
- Register bit definitions cover similar but different chips; using the wrong `WHO_AM_I` path can write incompatible bits.
- Structure fields mix bus-private state, user interfaces, PM, and IRQ state, increasing coupling between core and transport modules.

## Test/Build Signals

- Build signal: all LIS3 source files include this header and should agree on callback signatures and enum names.
- Runtime signal: successful variant detection validates `WHO_AM_I` constants and register maps.
- Integration signal: I2C and SPI transports compile and link against the exported prototypes and global `lis3_dev`.
