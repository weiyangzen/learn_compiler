# Research: sources/linux/drivers/iio/adc/viperboard_adc.c

## Purpose

This file implements a small IIO ADC child driver for the Nano River Technologies Viperboard USB MFD device. It exposes four 8-bit voltage channels backed by USB control transfers to the parent Viperboard controller.

## Important APIs/Data Structures

- `struct vprbrd_adc` stores the parent `struct vprbrd` pointer obtained from the platform device parent.
- `struct vprbrd_adc_msg` is the packed three-byte USB protocol payload containing command, channel, and returned value.
- `vprbrd_adc_iio_channels[]` declares four indexed `IIO_VOLTAGE` channels with only `IIO_CHAN_INFO_RAW`.
- `vprbrd_adc_iio_info` provides the IIO `.read_raw` callback.

## Control Flow

Probe allocates an IIO device, attaches the parent Viperboard state, assigns direct mode and the static channel table, then registers the IIO device. A raw read locks the parent USB buffer mutex, writes a `VPRBRD_ADC_CMD_GET` request with the selected channel, sends it via `usb_control_msg()`, reads the response with another control message, copies `admsg->val` into `*val`, unlocks, and returns `IIO_VAL_INT` if both transfers used the expected packet size.

## Dependencies

The driver depends on the Viperboard MFD core for `struct vprbrd`, shared `vb->buf`, `vb->lock`, USB device handles, request constants, and timeout values. It also depends on platform-driver binding and the IIO core.

## Integration Points

The platform driver name and module alias are `viperboard-adc`, so the MFD parent instantiates it as a child. Userspace sees a direct-mode IIO ADC named `viperboard adc` with four raw voltage inputs.

## Risks

The transfer buffer is shared with other Viperboard functions, making the parent mutex mandatory. The driver treats short USB transfers as `-EREMOTEIO` but still reads the returned byte before checking the receive size. There is no scale information, so consumers must know the board-level voltage range externally.

## Test/Build Signals

Build signal is `module_platform_driver(vprbrd_adc_driver)` plus `MODULE_ALIAS("platform:viperboard-adc")`. Runtime signals are successful child-device probe, four IIO channels, and raw reads that perform one outbound and one inbound USB control transfer without short-transfer errors.
