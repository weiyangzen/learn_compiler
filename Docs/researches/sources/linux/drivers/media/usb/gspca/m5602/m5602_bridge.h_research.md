# Research: sources/linux/drivers/media/usb/gspca/m5602/m5602_bridge.h

## Purpose
This header defines shared bridge-level constants, private device state, and helper prototypes for ALi m5602 gspca webcams. It is the common contract used by the m5602 core and sensor-specific files.

## Important APIs/Data Structures
The header declares many `M5602_*` register address macros for sensor control, frame dimensions, endpoint setup, clocking, GPIO, I2C, ADC, and scratch registers. `struct sd` embeds `struct gspca_dev`, stores the active `m5602_sensor`, frame counters, optional rotation thread, and several V4L2 control clusters for white balance, exposure, gain, and flips. Helper prototypes cover bridge and sensor reads/writes.

## Control Flow
The header does not execute code, but it defines how the m5602 core and sensors coordinate. Runtime code is expected to use `m5602_read_bridge()` and `m5602_write_bridge()` for bridge registers, and `m5602_read_sensor()`/`m5602_write_sensor()` for sensor I2C transactions through the bridge.

## Dependencies
It depends on `linux/slab.h`, `gspca.h`, and an externally defined `struct m5602_sensor` from the m5602 sensor/core files. Endpoint constants specify isochronous and interrupt endpoint addresses used by the runtime driver.

## Integration Points
This file is included by m5602 implementation objects listed in the m5602 Makefile. It integrates with the gspca core through first-field embedding of `struct gspca_dev`, and with V4L2 through stored control pointers and clusters.

## Risks
The register map is broad and hardware-specific; incorrect constants can affect bridge clocking, GPIO, or I2C bus state. The header references `struct m5602_sensor` without defining it, so include ordering matters. Control clusters mirror V4L2 control relationships and must match initialization in the core/sensor files.

## Test/Build Signals
Build checks should compile every m5602 object that includes this header and catch missing `struct m5602_sensor` declarations. Runtime signals should include successful bridge register reads/writes, sensor I2C transactions without `I2C_BUSY` timeouts, correct endpoint use, and stable frame counters during streaming.
