# Research: sources/linux/include/media/dvb_net.h

## Purpose
This header defines the DVB network interface layer that exposes IP-over-DVB style network devices backed by a demux. It provides real declarations when `CONFIG_DVB_NET` is enabled and stubs otherwise.

## Important APIs/Data Structures
- `DVB_NET_DEVICES_MAX` limits a DVB net instance to ten network devices.
- With `CONFIG_DVB_NET`, `struct dvb_net` stores the DVB device, net-device array, per-device state, exit flag, demux pointer, ioctl mutex, and remove mutex.
- `dvb_net_init()` registers the DVB network device support for an adapter and demux.
- `dvb_net_release()` unregisters and releases it.
- Without `CONFIG_DVB_NET`, `struct dvb_net` only stores `dvbdev` and the helpers are no-op/success stubs.

## Control Flow
When enabled, a DVB driver initializes `dvb_net` with an adapter and demux. Userspace operations create or remove network interfaces that use demux filters to receive encapsulated network data. Release marks exit/removal and unregisters devices while avoiding races with file operations and disconnect callbacks.

## Dependencies
The header includes `<linux/module.h>` and `media/dvbdev.h`; it forward-declares `struct net_device`. The real implementation also depends semantically on `struct dmx_demux`.

## Integration Points
It connects the DVB demux layer to the kernel networking stack and DVB device registration. It is optional and compiled out when network-over-DVB support is disabled.

## Risks
There are two concurrency domains: ioctl operations and removal/disconnect. The ten-device limit must be enforced. Stub builds can hide missing runtime functionality if callers do not check configuration. Demux filters backing network devices must be stopped before removal.

## Test/Build Signals
Builds should cover `CONFIG_DVB_NET=y/m` and disabled. Runtime tests should initialize/release, create maximum network devices, receive traffic through demux filters, remove devices during activity, and verify disabled builds return success without exposing network behavior.
