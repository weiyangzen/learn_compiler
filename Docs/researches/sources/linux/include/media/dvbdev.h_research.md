# Research: sources/linux/include/media/dvbdev.h

## Purpose
This header defines the DVB core device-registration layer. It models adapters and DVB device nodes, provides adapter/device registration APIs, generic file operations, media-controller integration, I2C module probing helpers, and legacy dynamic frontend attach macros.

## Important APIs/Data Structures
- `DVB_MAJOR`, `DVB_MAX_ADAPTERS`, `DVB_UNSET`, and `DVB_DEFINE_MOD_OPT_ADAPTER_NR()` define adapter numbering behavior.
- `enum dvb_device_type` identifies SEC, frontend, demux, DVR, CA, net, and deprecated video/audio/OSD devices.
- `struct dvb_adapter` stores adapter number, lists, name, MAC, private data, parent device/module, mutually exclusive frontend state, and optional media-controller state.
- `struct dvb_device` stores list/refcount, file operations, adapter, type, minor/id, reader/writer/user counters, wait queue, ioctl callback, optional media-controller entities, and private data.
- `struct dvbdevfops_node` tracks dynamically allocated file-operation templates.
- APIs include `dvb_register_adapter()`, `dvb_unregister_adapter()`, `dvb_register_device()`, `dvb_remove_device()`, `dvb_unregister_device()`, generic open/release/ioctl/usercopy, media graph helpers, I2C probe/release helpers, and `dvb_attach`/`dvb_detach` macros.

## Control Flow
Drivers register a `dvb_adapter`, then register frontend, demux, DVR, CA, net, or other device nodes under it. Generic open/release enforce device validity and reader/writer/user limits. Generic ioctl copies userspace data through `dvb_usercopy()` before invoking the device `kernel_ioctl`. Optional media-controller helpers create graph links. I2C helpers bind submodules, while legacy attach macros request module symbols dynamically when enabled.

## Dependencies
The header includes Linux types, poll, fs, list, and `media/media-device.h`. Optional sections depend on `CONFIG_MEDIA_CONTROLLER_DVB`, `CONFIG_I2C`, and `CONFIG_MEDIA_ATTACH`.

## Integration Points
All DVB subsystems use this layer: frontend registration, demux/dmxdev, CA, network, and adapter-level media-controller graphs. It is the common bridge from driver-private structures to `/dev/dvb/adapterX/*` device nodes.

## Risks
Device lifecycle is refcounted; `dvb_remove_device()` removes registration but does not free memory until refs drain. Reader/writer/user counters must be initialized correctly by templates. Media graph auto-creation has documented topology limitations. Legacy `dvb_attach` relies on symbol lookup and module refcounts and is deprecated in favor of I2C module probing.

## Test/Build Signals
Tests should register/unregister adapters and devices, open with read/write limits, issue generic ioctls, remove devices while filehandles exist, create media graphs in supported topologies, probe/release I2C modules, and build with media-controller/I2C/media-attach options enabled and disabled.
