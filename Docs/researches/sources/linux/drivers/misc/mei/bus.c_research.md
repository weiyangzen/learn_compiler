# Research: sources/linux/drivers/misc/mei/bus.c

## Purpose
This file implements the MEI client bus and exported `mei_cldev_*` APIs used by in-kernel MEI client drivers. It wraps core client send/receive, callback registration, client enable/disable, DMA mapping, GSC command transport, device matching, sysfs attributes, and bus rescanning.

## Important APIs/Data Structures
Major APIs include `mei_cldev_send*()`, `mei_cldev_recv*()`, `mei_cldev_enable()`, `mei_cldev_disable()`, `mei_cldev_dma_map()`, `mei_cldev_dma_unmap()`, `mei_cldev_send_gsc_command()`, and MEI client driver register/unregister helpers. `struct mei_cl_device` bridges a firmware client (`me_cl`), host client (`cl`), parent `mei_device`, work callbacks, vtag map, and device model object.

## Control Flow
Send validates state, MTU, queue limits, optional vtag support, allocates a write callback, and calls `mei_cl_write()`. Receive starts a read request if needed, waits unless nonblocking, then copies completed data. Enable links a host client, allocates vtags, and connects to firmware; disable unregisters callbacks, disconnects, flushes queues, and unlinks unless DMA remains mapped. Bus rescan allocates devices for firmware clients, applies fixups, and adds eligible devices.

## Dependencies
It depends on the MEI core structures in `mei_dev.h`, low-level client operations in `client.c`, Linux device model/bus APIs, workqueues, module reference counting, scatterlists, and UUID matching.

## Integration Points
MEI client drivers register on the `mei` bus with UUID/version tables. Transport drivers schedule rescans after firmware enumeration. GSC proxy and other subdrivers use the exported send/receive/enable APIs.

## Risks
Correct locking is central: device operations use `device_lock`, while device enumeration uses `cl_bus_lock`. Queue limits, blocking waits, runtime disconnects, and module references are common failure points.

## Test/Build Signals
Signals include `mei:` modalias uevents, sysfs attributes (`uuid`, `version`, `max_len`, etc.), successful client driver probes, and clean removal during firmware resets or transport unload.
