# Research: sources/linux/include/linux/most.h

## Purpose
`most.h` defines the Media Oriented Systems Transport core API shared by MOST host/device media drivers and application interface modules.

## Important APIs/Data Structures
Important enums describe interface type, channel direction, channel data type, and MBO status. Key structures are `most_channel_capability`, `most_channel_config`, `struct mbo`, `struct most_interface`, and `struct most_component`. APIs cover interface/component registration, MBO submit/get/put, enqueue stop/resume, channel start/stop, configfs subsystem registration, link add/remove, channel configuration setters, and interface registration notifications.

## Control Flow
An HDM registers a `most_interface` with channel capabilities. A component registers with mostcore, links to a channel, configures buffers and datatype/direction, starts the channel, receives MBOs through the interface `enqueue` callback, and completes transfers by calling the MBO completion path. Poison/stop paths require the HDM to return owned MBOs before deregistration.

## Dependencies
It depends on kernel types, device model structures, modules, DMA address types, and list infrastructure through included device headers.

## Integration Points
Used by MOST core, HDM bus drivers such as USB/PCIe/MediaLB variants, configfs control, and upper-layer components that consume MOST channels.

## Risks
MBO ownership rules are strict; touching an MBO while owned by an HDM or unloading with outstanding MBOs can race or leak memory. Channel capability/config mismatch can cause truncated buffers or unsupported traffic types.

## Test/Build Signals
Build signals include MOST core, HDM, and component module compilation. Runtime signals include interface registration in sysfs/configfs, link creation, channel start/stop, buffer completion accounting, and clean deregistration with no outstanding MBOs.
