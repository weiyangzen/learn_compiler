# Research: sources/linux/drivers/gpu/host1x/bus.c

## Purpose
Implements the host1x logical bus, composite device assembly, client registration, driver registration, client suspend/resume reference counting, and host1x buffer-object pin mapping cache.

## Important APIs/Data Structures
Internal global lists track idle clients, registered host1x drivers, and host1x controllers. `struct host1x_subdev` maps a device-tree node to a host1x client. Exported APIs include `host1x_device_init/exit`, controller register/unregister, driver register/unregister, client init/register/unregister, client suspend/resume, and BO pin/unpin.

## Control Flow
Driver registration creates one logical `host1x_device` per host1x controller and parses matching DT subdevices. Client registration either activates a matching subdevice or enters the idle list. When all required subdevices are active, the logical device is added to the host1x bus and probed. Removal reverses active subdevices, devices, and clients. BO pinning reuses cached mappings or calls object pin ops and unpin uses kref cleanup.

## Dependencies
The file depends on Linux device/bus infrastructure, OF matching, debugfs/seq_file, DMA mapping parameters, host1x public client/BO APIs, and internal `dev.h`.

## Integration Points
This is the coordination layer between the physical host1x controller, subsystem drivers, and individual host1x clients. It exports symbols used by Tegra DRM/media clients and creates the `host1x` bus type for logical device binding.

## Risks
Correctness depends on global and per-device mutex ordering across clients, drivers, and devices. The code has comments noting cleanup complexity for recursive subdevice add and client list movement. BO cache lifetime depends on balanced pin/unpin references.

## Test/Build Signals
Build requires host1x core and public headers. Runtime signals include host1x bus device creation, debugfs `devices` output, client init/exit ordering, suspend/resume usecount logs, and DMA mapping cache behavior.
