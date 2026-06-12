# Research: sources/linux/drivers/media/i2c/rdacm21.c

## Purpose

`rdacm21.c` is a V4L2 subdevice driver for the IMI RDACM21 GMSL camera module. The module uses a MAX9271 serializer and an OV490 ISP that controls an OV10640 sensor. The driver configures the serializer, releases and initializes the ISP/sensor chain, reads firmware-derived output dimensions from OV490 registers, and exposes a fixed YUYV source format.

## Important APIs/Data Structures

- `struct rdacm21_device` stores device pointer, embedded MAX9271 serializer object, dummy I2C client for the OV490 ISP, subdev, media pad, discovered mbus format dimensions, pixel-rate control handler, address pair, and OV490 page cache.
- `ov490_regs_wizard[]` is the ISP configuration table for embedded-line disabling, PCLK polarity workaround, FSIN routing, OV10640 FSIN/HFLIP setup, and host command triggers.
- `ov490_set_page()`, `ov490_read_reg()`, and `ov490_write_reg()` implement paged OV490 32-bit logical register access over a 16-bit register window.
- `ov10640_power_up()` uses OV490 GPIO registers to power and reset the downstream OV10640.
- `ov10640_check_id()` uses OV490's undocumented SCCB slave registers to verify downstream sensor communication.

## Control Flow

Probe allocates state, reads two firmware `reg` addresses, creates a dummy I2C client for the default OV490 address, calls `rdacm21_initialize()`, initializes the V4L2 subdevice, adds a fixed 55 MHz pixel-rate control, initializes a source pad, and registers asynchronously.

`rdacm21_initialize()` wakes the serializer, disables serial output, programs reverse-channel I2C timing, verifies MAX9271 ID, asserts OV490 reset through serializer GPIO1, configures GMSL, changes the serializer address, programs I2C translation for the OV490, releases reset, initializes the OV490, and raises reverse-channel threshold.

`ov490_initialize()` powers up the OV10640 through OV490 GPIOs, waits for OV490 PID access, checks OV490 ID `0x0490`, waits for ISP firmware output-enable status, verifies the OV10640 ID through OV490 SCCB bridge registers, writes the OV490 table, reads output width/height from firmware-populated ISP size registers, and configures DVP bus width/order. Streaming toggles only the MAX9271 serial link.

## Dependencies

The file depends on Linux I2C, firmware property APIs, delays, V4L2 async/control/subdev APIs, media entity support, and the local `max9271.h` serializer abstraction. Hardware dependencies include a MAX9271 reverse-channel path, OV490 firmware booting from serial flash, and OV490 access to the OV10640 over SCCB.

## Integration Points

- OF compatible: `imi,rdacm21`.
- Creates a dummy I2C client for the remote OV490 ISP and then updates its translated address.
- Uses MAX9271 helpers for serializer wakeup, link gating, I2C timing, GPIO reset, GMSL configuration, address reassignment, translation, and reverse-channel threshold.
- Exposes one source pad as `MEDIA_ENT_F_CAM_SENSOR` with `MEDIA_BUS_FMT_YUYV8_1X16`, sRGB colorspace, BT.601 encoding, full-range quantization, and no transfer function.
- Publishes fixed OV10640 pixel rate as a V4L2 control.

## Risks

- OV490 SCCB slave register semantics are documented in comments as undocumented and arbitrarily named, so downstream sensor access is fragile.
- The driver depends on OV490 firmware boot and serial-flash contents; output dimensions are discovered from firmware registers rather than fixed in source.
- Stream control only gates the serializer link, not the OV490/OV10640 pipeline.
- Initialization has multiple timeout loops for OV490 PID, firmware output enable, and OV10640 ID; failures may indicate reset timing, firmware, reverse-channel, or sensor problems.
- Remove unregisters controls and the dummy I2C device but does not call media entity cleanup in the shown code, which should be considered when auditing resource lifecycle.

## Test/Build Signals

Build requires the MAX9271 helper interface and V4L2 media support. Runtime validation should cover serializer configuration, I2C translation, OV490 reset and ID detection, firmware boot timeout handling, OV10640 SCCB ID checking, register-table programming, discovered width/height reporting, fixed pixel-rate control, and stream enable/disable over the GMSL link.
