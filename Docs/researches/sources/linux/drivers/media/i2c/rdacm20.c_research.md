# Research: sources/linux/drivers/media/i2c/rdacm20.c

## Purpose

`rdacm20.c` is a V4L2 subdevice driver for the IMI RDACM20 GMSL camera module. The module combines an OmniVision OV10635 parallel-output sensor with a Maxim MAX9271 serializer. The driver configures the serializer, brings the remote sensor out of reset, changes its I2C address, writes a large OV10635 initialization table, and exposes a fixed UYVY 1280x800 source format.

## Important APIs/Data Structures

- `struct rdacm20_device` stores device pointer, embedded `struct max9271_device`, dummy I2C client for the OV10635 sensor, subdev, media pad, control handler, and two firmware-provided I2C addresses.
- `ov10635_regs_wizard[]` is the large static sensor configuration table for timing, ISP/color pipeline, FIFO, BT.601/DVP output, and streaming setup.
- `ov10635_read16()`, `ov10635_write()`, and `ov10635_set_regs()` perform raw 16-bit-register sensor I2C access.
- Subdev ops expose fixed format enumeration/get/set and stream control.
- Pixel rate is exposed as a fixed read-only-style standard control value of 44 MHz.

## Control Flow

Probe reads two `reg` address values from firmware, creates a dummy I2C client at the default OV10635 address, calls `rdacm20_initialize()`, initializes the V4L2 subdevice/control/media pad, and registers the subdevice.

Initialization wakes the MAX9271, disables the serial link during configuration, sets reverse-channel I2C timing, asserts the OV10635 reset through serializer GPIO1, configures and verifies the GMSL serializer, changes the serializer address, releases the sensor reset, retries OV10635 ID reads, changes the sensor I2C address, writes the full OV10635 register table, logs successful identification, and raises the serializer reverse-channel threshold.

Streaming only calls `max9271_set_serial_link()` to enable or disable the GMSL serial link. The sensor register table already places the sensor in streaming mode, and the serializer link is gated until a valid pixel clock is available.

## Dependencies

The file depends on Linux I2C, firmware property APIs, V4L2 async/control/subdev APIs, media entity/pad APIs, delays, and the local `max9271.h` serializer helper interface. It assumes a remote deserializer topology that allows MAX9271 reverse-channel communication and a `reg` property containing serializer and translated sensor addresses.

## Integration Points

- OF compatible: `imi,rdacm20`.
- Uses `i2c_new_dummy_device()` for the remote OV10635 sensor behind the serializer.
- Integrates tightly with MAX9271 helper functions for wakeup, I2C timing, GPIO control, GMSL link configuration, ID verification, address reassignment, serial-link gating, and reverse-channel threshold.
- Exposes one fixed source pad with `MEDIA_BUS_FMT_UYVY8_1X16`, RAW colorspace metadata, BT.601 encoding, full-range quantization, and no transfer function.
- Shutdown forces stream-off by disabling the serializer serial link.

## Risks

- Sensor programming is a large opaque table; small register changes can affect timing, color processing, pixel ordering, or serializer compatibility.
- Probe error cleanup calls media entity cleanup even when pad initialization may not have succeeded, so lifecycle assumptions should be checked around failure paths.
- The driver depends on correct address translation and reverse-channel reliability; failed or noisy GMSL communication appears as sensor ID/read/write failures.
- Sensor stream state is not independently controlled at V4L2 stream time; only the serializer link is toggled.
- Comments note possible conflicts with embedded MCU programming and reverse-channel amplitude requirements.

## Test/Build Signals

Build requires the MAX9271 helper header/implementation and V4L2 media support. Runtime validation should include firmware `reg` parsing, serializer ID/configuration, OV10635 ID retry path, address reassignment, full register-table programming, fixed format reporting, pixel-rate control, stream enable/disable over GMSL, and shutdown stream-off behavior.
