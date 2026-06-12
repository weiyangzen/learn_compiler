# Research: sources/linux/drivers/media/dvb-frontends/rtl2832_sdr.h

## Purpose

`rtl2832_sdr.h` defines the platform-data contract for the RTL2832 SDR platform driver. It connects the SDR V4L2 layer to the already-probed demod, tuner, and USB bridge by passing clock/tuner metadata, the demod regmap, the DVB frontend, optional V4L2 tuner subdev, and DVB USB device.

## Important APIs/Data Structures

- `struct rtl2832_sdr_platform_data` carries `clk`, `tuner`, `regmap`, `dvb_frontend`, `v4l2_subdev`, and `dvb_usb_device`.
- `RTL2832_SDR_TUNER_*` constants mirror supported tuner IDs needed by the SDR driver for tuner-specific ADC/AGC programming and control setup.

## Control Flow

This header defines data only. The USB bridge creates a platform device named `rtl2832_sdr` with this platform data. During `rtl2832_sdr_probe()`, the SDR driver reads these fields to select supported controls, access demod registers, power or configure the tuner, and stream from the bridge USB device.

## Dependencies

It includes Linux I2C declarations, V4L2 subdev declarations, and DVB frontend declarations. The `regmap` and `dvb_usb_device` pointers are used opaquely in the header and concretely in the SDR implementation.

## Integration Points

The header is shared between the RTL28xx bridge code that instantiates the platform device and `rtl2832_sdr.c` that consumes it. Tuner ID values must remain synchronized with `rtl2832.h` and the bridge's own tuner identification values.

## Risks

The platform data is pointer-heavy and assumes the parent bridge keeps the referenced demod frontend, regmap, tuner subdev, and USB device valid for the SDR device lifetime. Tuner ID drift across duplicate lists can make `rtl2832_sdr.c` reject or misprogram hardware. Missing `v4l2_subdev` is supported for some paths but shifts behavior to older DVB tuner operations.

## Test/Build Signals

The header is validated by building the SDR platform driver and bridge code together. Runtime signals include successful SDR probe with non-null platform data, recognized tuner IDs, valid regmap access, a live DVB frontend pointer, and working USB capture through the passed `dvb_usb_device`.
