# Research: sources/linux/drivers/media/platform/samsung/s3c-camif/camif-core.c

## Purpose
This file is the platform-driver and media-device core for the S3C CAMIF driver. It registers the platform device, allocates `struct camif_dev`, maps registers, requests interrupts, manages clocks and runtime PM, registers the sensor and CAMIF media entities, and provides shared format/scaler helpers.

## Important APIs/Data Structures
The file defines the supported `camif_formats[]`, clock name table, per-SoC `struct s3c_camif_variant` data, `struct s3c_camif_drvdata`, and the `s3c_camif_driver`. Exported helpers used by capture code are `s3c_camif_find_format()` and `s3c_camif_get_scaler_config()`.

## Control Flow
Probe validates platform data, copies sensor data, maps MMIO, requests one IRQ per video path, acquires GPIOs, creates the CAMIF subdev, prepares clocks, sets the sensor clock rate, initializes defaults, resumes runtime PM, registers the media and V4L2 devices, creates the sensor subdevice, registers subdev nodes and video nodes, creates immutable media links, then registers the media device. Remove reverses those steps. Runtime resume enables gate and camera clocks; runtime suspend disables them.

## Dependencies
It depends on platform data from `<media/drv-intf/s3c_camif.h>`, I2C sensor registration, the V4L2/media controller core, videobuf2 DMA-contig, clocks, GPIO callbacks, platform IRQ/resources, and capture-file helpers declared in `camif-core.h`.

## Integration Points
This file glues `camif-capture.c` video/subdev registration into the platform lifecycle and calls `camif_register_sensor()` to attach the external camera. It sets `v4l2_dev->mdev`, creates immutable pad links, and supplies SoC variant limits consumed by format, crop, scaler, and register code.

## Risks
Probe ordering is sensitive: defaults must be set before sensor registration because sensor format can override them. The driver requires legacy platform data with GPIO callbacks, and probe defers when the I2C sensor is unavailable. Error unwinding spans media, V4L2, clock, PM, GPIO, and subdev state.

## Test/Build Signals
Successful build requires the platform CAMIF driver objects and media/V4L2 dependencies. Runtime signals are probe messages, sensor subdev registration, two `/dev/video*` CAMIF nodes, media graph registration, and runtime PM clock transitions.
