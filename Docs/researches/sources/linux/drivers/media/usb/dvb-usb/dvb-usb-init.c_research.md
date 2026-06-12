# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-init.c

## Purpose
This file implements the top-level dvb-usb device lifecycle: probe-time allocation, cold/warm USB ID matching, firmware loading, device power reference handling, common initialization, adapter/frontend/remote setup, and disconnect cleanup.

## Important APIs/Data Structures
- Module parameters: `debug`, `disable_rc_polling`, and `force_pid_filter_usage`.
- `dvb_usb_adapter_init` allocates adapter/frontend private state, decides PID filtering mode, initializes streams, DVB registration, and frontends.
- `dvb_usb_adapter_exit`, `dvb_usb_init`, and `dvb_usb_exit` stage cleanup in reverse order.
- `dvb_usb_find_device` matches cold and warm USB IDs in a property table and calls optional `identify_state`.
- `dvb_usb_device_power_ctrl` reference-counts power transitions and calls device `.power_ctrl` only on 0-to-1 or 1-to-0 changes.
- `dvb_usb_device_init` and `dvb_usb_device_exit` are exported probe/disconnect entry points.

## Control Flow
Device probe copies the property block, finds the matching device description, downloads firmware for cold IDs, stores USB interface data, then calls `dvb_usb_init`. Initialization sets mutexes, allocates private state, powers on, registers I2C, initializes adapters/frontends/streams/DVB, starts remote support, and powers off. Disconnect clears interface data and calls cleanup for remote, adapters, I2C, private destructor, and allocations.

## Dependencies
The file includes `dvb-usb-common.h` and depends on firmware loading, I2C init/exit, stream init/exit, DVB adapter/frontend init/exit, remote init/exit, USB core APIs, and property callbacks provided by device drivers.

## Integration Points
Every device driver in this subset calls `dvb_usb_device_init` from USB probe and usually uses `dvb_usb_device_exit` for disconnect. Device property tables drive the entire lifecycle: capabilities, firmware, USB controller type, adapter count, frontend callbacks, I2C algorithm, remote settings, power hooks, and private allocation sizes.

## Risks
Partial-failure cleanup is complex. Adapter private cleanup in `dvb_usb_adapter_init` only frees the current adapter's `priv` on some errors and frontend-private allocations require careful ownership. PID filtering mode depends on USB speed and caps; wrong caps can overload USB full-speed links or unnecessarily restrict feeds. Cold firmware paths may return before warm initialization depending on `.no_reconnect` and firmware return code.

## Test/Build Signals
Build should export `dvb_usb_device_init` and `dvb_usb_device_exit`. Runtime signals include correct cold/warm detection, firmware download behavior, power callback reference transitions, I2C registration, adapter/frontend/remote creation, PID filter mode logging, and complete disconnect cleanup without leaked state or dangling interface data.
