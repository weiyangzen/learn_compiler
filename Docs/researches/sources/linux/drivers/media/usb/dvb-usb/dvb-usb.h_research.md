# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb.h

## Purpose
`dvb-usb.h` is the public contract for legacy DVB USB drivers in this subset. It defines the device, adapter, frontend, remote-control, firmware, and USB streaming property structures consumed by individual drivers and by the DVB USB core.

## Important APIs/Data Structures
Key structures are `dvb_usb_device_properties`, `dvb_usb_adapter_properties`, `dvb_usb_adapter_fe_properties`, `dvb_usb_device`, `dvb_usb_adapter`, `dvb_usb_fe_adapter`, `usb_data_stream`, and `usb_data_stream_properties`. Important exported APIs are `dvb_usb_device_init()`, `dvb_usb_device_exit()`, `dvb_usb_generic_rw()`, `dvb_usb_generic_write()`, `usb_cypress_load_firmware()`, and `dvb_usb_get_hexline()`. The header also defines debug/log helpers, remote-control helpers, USB transfer type constants, and adapter capability bits such as `DVB_USB_ADAP_HAS_PID_FILTER`.

## Control Flow
Drivers fill a `dvb_usb_device_properties` table and pass it to `dvb_usb_device_init()` from their USB probe function. The core then uses callback pointers for firmware, power, I2C, frontend/tuner attachment, PID filtering, streaming, MAC reading, and remote polling. Streaming setup is declarative through `usb_data_stream_properties`; runtime stream callbacks are stored in `usb_data_stream`.

## Dependencies
The header depends on Linux USB, firmware, mutex, input, rc-core, DVB frontend/demux/network/dmxdev headers, `dvb-pll.h`, and `media/dvb-usb-ids.h`.

## Integration Points
All listed DVB USB drivers include this header directly or through a device header. `usb-urb.c` consumes `usb_data_stream`; probe paths consume `dvb_usb_device_properties`; frontend modules store `dvb_frontend` pointers in `dvb_usb_fe_adapter`.

## Risks
The contract is callback-heavy and includes hard limits such as `MAX_NO_OF_ADAPTER_PER_DEVICE`, `MAX_NO_OF_FE_PER_ADAP`, and `MAX_NO_URBS_FOR_DATA_STREAM`. A property mismatch can fail late during probe or streaming. Comments note the structures need cleanup, so unused or legacy fields can obscure required behavior.

## Test/Build Signals
Build success depends on all users matching these prototypes and constants. Runtime signals are successful `dvb_usb_device_init()` probe, I2C adapter registration, frontend attach, remote setup, and URB stream initialization.
