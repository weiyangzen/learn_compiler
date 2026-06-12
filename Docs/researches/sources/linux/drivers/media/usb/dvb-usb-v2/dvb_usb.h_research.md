# Research: sources/linux/drivers/media/usb/dvb-usb-v2/dvb_usb.h

## Purpose
This header is the public contract for the dvb-usb-v2 framework. It defines helper macros, stream descriptors, driver-info wrappers, remote-control configuration, adapter/device property tables, runtime device/adapter objects, and exported core APIs used by concrete USB DVB drivers.

## Important APIs/data structures
Pointer helpers include `adap_to_d()`, `adap_to_priv()`, `fe_to_d()`, and related macros. Stream macros are `DVB_USB_STREAM_BULK()` and `DVB_USB_STREAM_ISOC()`. `DVB_USB_DEVICE()` embeds a `struct dvb_usb_driver_info` in USB ID table `driver_info`. Major structures are `dvb_usb_rc`, `usb_data_stream_properties`, `dvb_usb_adapter_properties`, `dvb_usb_device_properties`, `usb_data_stream`, `dvb_usb_adapter`, and `dvb_usb_device`.

## Control Flow
Concrete drivers create `dvb_usb_device_properties` and pass them indirectly through USB IDs. `dvb_usbv2_probe()` reads those properties, allocates `dvb_usb_device`, initializes firmware/I2C/adapters/frontend/tuner/RC, and later `dvb_usbv2_disconnect()` tears them down. Feed start/stop in the core uses adapter properties and stream descriptors to submit or kill URBs.

## Dependencies
The header depends on Linux USB input and firmware APIs, RC core, media controller, DVB frontend/demux/net/dmxdev APIs, and DVB USB ID definitions.

## Integration Points
Every listed concrete driver uses this header for lifecycle callbacks, property tables, stream endpoint declarations, module adapter numbering, and USB ID matching. It also exposes generic bulk read/write helpers and suspend/resume/reset-resume functions to USB drivers.

## Risks
The framework encodes maximum adapter/frontend/URB counts in macros, so drivers must fit those limits. Callback ordering and pointer helper assumptions require that `dvb_adapter.priv` and frontend `dvb` fields are initialized by the core before driver callbacks use them. Property callbacks are broad and can be partially NULL, so core code must tolerate optional behavior.

## Test/Build Signals
Compilation failures here are broad because all v2 drivers include it. Runtime signals include correct `/dev/dvb/adapter*/frontend*` registration, RC device registration, stream endpoint setup, power reference counting, suspend/resume behavior, and generic bulk control operations.
