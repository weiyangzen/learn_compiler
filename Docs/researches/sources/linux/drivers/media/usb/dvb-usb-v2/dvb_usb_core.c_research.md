# Research: sources/linux/drivers/media/usb/dvb-usb-v2/dvb_usb_core.c

## Purpose
This file implements the shared dvb-usb-v2 lifecycle: firmware loading, I2C adapter registration, RC registration/polling, USB stream setup, demux/feed control, DVB adapter/frontend registration, power reference counting, probe/disconnect, and suspend/resume.

## Important APIs/data structures
Exported APIs are `dvb_usbv2_probe()`, `dvb_usbv2_disconnect()`, `dvb_usbv2_suspend()`, `dvb_usbv2_resume()`, and `dvb_usbv2_reset_resume()`. Key internals include `dvb_usbv2_init()`, `dvb_usbv2_exit()`, `dvb_usbv2_adapter_init()`, frontend wrappers `dvb_usb_fe_init()`/`dvb_usb_fe_sleep()`, feed handlers `dvb_usb_start_feed()`/`dvb_usb_stop_feed()`, and RC helpers.

## Control Flow
Probe validates USB ID driver info, allocates `dvb_usb_device` and private state, calls optional driver probe, handles cold/warm detection and firmware download, then initializes power, config, I2C, adapters, frontends, tuners, device init, and RC. Feed start waits for frontend init, selects stream completion mode, submits URBs, enables PID filtering, and calls driver streaming control. Feed stop removes PID entries, stops streaming, kills URBs, and wakes sleepers. Disconnect reverses RC, adapters, I2C, driver exit/disconnect, and memory allocation.

## Dependencies
The file depends on `dvb_usb_common.h`, media controller APIs, DVB core APIs, firmware loading, RC core, I2C, USB, workqueues, module parameters, and concrete driver property callbacks.

## Integration Points
Concrete drivers integrate entirely through `struct dvb_usb_device_properties` callbacks and adapter stream properties. The core also exports generic device PM callbacks for USB driver tables and mediates `dvb_register_adapter()`, demux, dmxdev, dvb_net, frontend registration, and media graph creation.

## Risks
Ordering is critical: partial initialization errors call `dvb_usbv2_exit()` and optional driver disconnect, while adapter exit loops in reverse. Feed count drives streaming lifetime, so mismatched start/stop calls can leave URBs submitted or stop active streams. Power reference counting assumes balanced frontend init/sleep. RC polling is asynchronous and must be cancelled before unregistering devices.

## Test/Build Signals
Build requires DVB, USB, I2C, RC, and optional media-controller support. Runtime signals include cold/warm logs, firmware request logs, adapter/frontend/media registration, MAC logging, PID filter messages, RC device creation, feed-driven stream start/stop, and clean disconnect/suspend/resume without leaked resources.
