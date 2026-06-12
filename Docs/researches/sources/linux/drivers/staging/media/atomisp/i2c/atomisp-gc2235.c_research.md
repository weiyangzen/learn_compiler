# Research: sources/linux/drivers/staging/media/atomisp/i2c/atomisp-gc2235.c

## Purpose
This file implements an AtomISP-specific V4L2 I2C subdevice driver for the GalaxyCore GC2235 2MP raw camera sensor. It handles register programming, power sequencing, format selection, streaming, exposure control, and AtomISP platform registration.

## Important APIs/Data Structures
The driver uses `struct gc2235_device`, `struct gc2235_reg`, resolution tables, and platform hooks from AtomISP gmin support. Important operations include `gc2235_read_reg()`, `gc2235_write_reg()`, buffered register-array writing, `gc2235_s_power()`, `gc2235_set_fmt()`, `gc2235_s_stream()`, `gc2235_s_config()`, V4L2 ctrl handling for exposure, and ACPI matching on `INT33F8`.

## Control Flow
Probe allocates state, initializes a V4L2 I2C subdev, obtains AtomISP platform data via `gmin_camera_platform_data()`, powers/configures/detects the sensor, initializes controls and media pads, then registers with AtomISP. Power-up sequences regulators, clock, and GPIOs through platform callbacks before initialization register writes. Format setting chooses the nearest preview resolution, writes mode registers through `gc2235_startup()`, and sets the raw Bayer media bus code. Streaming writes predefined stream-on/off register arrays.

## Dependencies
The driver depends on I2C, ACPI, V4L2 subdev/media controller APIs, AtomISP gmin platform data, sensor register definitions from `gc2235.h`, and platform callbacks for voltages, clock, GPIO, and CSI configuration.

## Integration Points
It integrates as an I2C driver matched by ACPI ID `INT33F8`, registers a V4L2 subdevice with AtomISP, exposes a source media pad, and handles the AtomISP private exposure ioctl `ATOMISP_IOC_S_EXPOSURE`.

## Risks
The driver is tightly coupled to AtomISP-specific platform callbacks and private ioctls. The global `is_init` affects startup sequencing across device state. Register-array batching assumes consecutive 8-bit addresses. Some return values are overwritten in exposure writes, and media bus code values differ between enum and set/get paths. Error cleanup calls `gc2235_remove()` in some probe paths, which assumes platform data is valid.

## Test/Build Signals
Build signals include `atomisp-gc2235.o` compiling with AtomISP and V4L2 headers. Runtime signals include ACPI probe on `INT33F8`, successful sensor ID detection, media entity/pad initialization, AtomISP I2C module registration, format enumeration, exposure control reads, and stream-on/off register writes.
