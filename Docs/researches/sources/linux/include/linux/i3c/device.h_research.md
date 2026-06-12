# Research: sources/linux/include/linux/i3c/device.h

## Purpose
This header defines the I3C device-driver interface. It covers I3C error codes, SDR/HDR transfer descriptors, device identity and capability information, driver matching macros, driver registration, combined I2C/I3C driver registration, private transfers, device info access, and in-band interrupt setup.

## Important APIs/Data Structures
`enum i3c_error_code` exposes I3C M0/M1/M2 error details. `enum i3c_xfer_mode` identifies HDR DDR/TSP/TSL and SDR modes. `struct i3c_xfer` describes a private transfer with direction or HDR command, length, actual length, DMA-able data pointer, and error code. `struct i3c_device_info` stores PID, BCR, DCR, static/dynamic addresses, HDR capabilities, max data speeds, IBI payload length, turnaround time, and max SDR lengths. `struct i3c_driver` embeds `device_driver` plus probe/remove and ID table. IBI setup uses `struct i3c_ibi_setup` and `struct i3c_ibi_payload`.

## Control Flow
An I3C driver registers with `i3c_driver_register()` or `module_i3c_driver()`. Matching uses ID-table macros such as `I3C_DEVICE()` or `I3C_CLASS()`. Drivers call `i3c_device_do_xfers()` for private SDR/HDR transfers and inspect per-transfer error codes when `-EIO` occurs. Dual-mode devices can register I2C and I3C drivers together; the helper registers I2C first and unregisters it if I3C registration fails. IBI users request slots and a handler, enable IBI delivery, handle payloads in workqueue context, then disable/free resources.

## Dependencies
The header depends on bit operations, device core, I2C core, kconfig helpers, module/device ID definitions, and `CONFIG_I3C` for transfer support. Combined registration depends on I2C driver registration APIs.

## Integration Points
It integrates with I3C core device enumeration, master controller transfer execution, driver core matching, I2C fallback mode for dual-protocol devices, and IBI workqueue delivery.

## Risks
Transfer buffers must be DMA-able. IBI slot counts must be high enough or interrupts can be lost. Dual registration must handle partial failure correctly, as this helper does. When `CONFIG_I3C` is disabled, transfer APIs return `-EOPNOTSUPP` and supported modes are zero, while combined driver registration still registers the I2C side.

## Test/Build Signals
Build with `CONFIG_I3C` enabled and disabled, and with dual I2C/I3C drivers. Runtime signals include driver match by manufacturer/part/DCR, SDR and HDR transfers, detailed error propagation, `i3c_device_get_info()` contents after enumeration, SETDASA operation, IBI request/enable/disable/free, and fallback I2C-only registration.
