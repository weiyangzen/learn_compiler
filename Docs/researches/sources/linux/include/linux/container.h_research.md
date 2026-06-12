# Research: sources/linux/include/linux/container.h

## Purpose
Declares the generic container bus interface, a pseudo bus used for firmware-described container relationships.

## Important APIs/Data Structures
The header exposes `extern const struct bus_type container_subsys`. `struct container_dev` embeds `struct device` and supplies an optional `offline()` callback. `to_container_dev()` converts from the embedded `struct device` back to the containing `struct container_dev`.

## Control Flow
There is no local runtime flow in the header. Drivers or platform code use the declared bus type and `struct container_dev` shape to register devices under the container subsystem; implementation lives in the driver core area.

## Dependencies
The file depends on the Linux driver model through `linux/device.h` and `struct bus_type`.

## Integration Points
Container devices integrate with sysfs and driver-core bus enumeration through `container_subsys`. Power-management or firmware/platform code can use `offline()` and the embedded device object to represent grouping devices that do not map to conventional hardware buses.

## Risks
The header is small, but the declared bus type is global driver-model state. Incorrect embedded-device lifetime handling can create stale sysfs/device links or invalid `to_container_dev()` conversions.

## Test/Build Signals
Build code that references `container_subsys` and registers container devices. Runtime signals include successful device creation/removal under the expected bus and clean sysfs teardown.
