# Research: sources/linux/include/linux/enclosure.h

## Purpose
Defines the generic enclosure services interface for modeling chassis/enclosure components such as disks, ports, expanders, and controllers.

## Important APIs/Data Structures
Enums describe component types, SES-like status values, and indicator settings. `struct enclosure_component_callbacks` provides get/set callbacks for status, fault, active, locate, power, and ID display. `struct enclosure_component` embeds a component device and state fields. `struct enclosure_device` embeds an enclosure device, callback table, component count, and flexible component array. APIs include `enclosure_register()`, `enclosure_unregister()`, component allocation/registration, add/remove device, find, and iteration helpers.

## Control Flow
An enclosure provider registers an enclosure, allocates/registers components, attaches physical devices to components, and services sysfs or subsystem requests through callbacks. Consumers can find and iterate enclosures by backing device.

## Dependencies
Includes `linux/device.h` and `linux/list.h`.

## Integration Points
Connects SCSI/SES, SAS, storage chassis, and other enclosure-aware drivers with the Linux device model.

## Risks
Callback implementations must synchronize with hardware state and component lifetime. Flexible array sizing in `enclosure_device` requires allocation by helper APIs.

## Test/Build Signals
Signals include enclosure class device registration, sysfs attribute reads/writes invoking callbacks, component attach/remove tests, and builds of storage enclosure providers.
