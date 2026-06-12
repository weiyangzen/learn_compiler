# Research: sources/linux/drivers/media/usb/as102/as102_drv.h

## Purpose
This header defines the central AS102 driver state shared between the DVB layer, USB transport, firmware upload, and AS10x command code.

## Important APIs/data structures
`struct as10x_bus_adapter_t` stores the USB device, command mutex, command token storage, command transaction ID, command/response pointers, and low-level operation callbacks. `struct as102_dev_t` stores the device name, bus adapter, kref, eLNA configuration, DVB adapter/frontend/demux/dmxdev, streaming mutex, coherent stream buffer, stream count, and URB array. Constants include `AS102_USB_BUF_SIZE`, `MAX_STREAM_URB`, and `AS102_DEVICE_MAJOR`.

## Control flow
The header does not execute logic, but it defines the ownership graph used by all AS102 code. Probe fills `as102_dev_t`, points `bus_adap.cmd` and `bus_adap.rsp` at the USB token storage, and the DVB and USB layers later mutate stream counters and URB arrays through this shared state.

## Dependencies
It includes USB, DVB demux/frontend/dmxdev, `as10x_handle.h`, `as10x_cmd.h`, and `as102_usb_drv.h`.

## Integration points
The prototypes `as102_dvb_register()` and `as102_dvb_unregister()` are called by `as102_usb_drv.c`. The external `as102_usb_driver` is consumed by `as102_drv.c` for module registration.

## Risks
The header creates circular-looking include relationships between command, handle, and USB headers. Shared command buffers require all callers to honor `bus_adap.lock`. Stream state is split between DVB feed counting and USB URB lifecycle, so fields should not be repurposed casually.

## Test/build signals
Compile-time success across all AS102 objects is the main signal. Type changes here should be validated by rebuilding the AS102 module and checking for structure-field users in the USB, DVB, firmware, and command files.
