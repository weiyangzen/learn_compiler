# Research: sources/linux/include/uapi/linux/usbip.h

## Purpose
This header exports USB/IP device status values and URB flag bits shared by USB/IP userspace tooling and kernel code.

## Important APIs/Data Structures
`enum usbip_device_status` represents exported/imported device state. `USBIP_URB_*` constants mirror important URB flags such as short-not-ok, isochronous ASAP, zero packet, no interrupt, free buffer, direction, DMA mapping type, setup mapping, and temporary alignment handling.

## Control Flow
USB/IP code serializes USB request state between host and remote side. Device status values drive attach/export lifecycle, while URB flags preserve transfer behavior across the network boundary.

## Dependencies
The file is self-contained.

## Integration Points
It integrates USB/IP userspace daemons/tools with kernel USB/IP drivers and remote USB transfer serialization.

## Risks
Flags must remain synchronized with kernel URB semantics. Direction and DMA/local-mapping flags should be sanitized when crossing process or network boundaries.

## Test/Build Signals
Build signals include USB/IP tooling compilation. Runtime signals include correct device attach/detach state reporting and successful remote USB transfers preserving URB flags.
