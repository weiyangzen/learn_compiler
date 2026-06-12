# Research: sources/linux/include/linux/raid_class.h

## Purpose
This header defines a generic transport class interface for exposing RAID topology and state through the device model.

## Important APIs/data structures
`struct raid_template` wraps a `transport_container`. `struct raid_function_template` supplies callbacks for RAID detection, resync reporting, and state reporting. `enum raid_state` and `enum raid_level` describe visible RAID status and layout. `struct raid_data` stores component list/count, level, state, and resync progress. `RAID_MAX_RESYNC` defines 100 percent as 10000. `DEFINE_RAID_ATTRIBUTE` generates get/set helpers for `level`, `resync`, and `state`. Public APIs are `raid_class_attach()` and `raid_class_release()`.

## Control flow
A driver attaches a RAID function template to obtain a class template. Class devices then store `raid_data`, and generated helpers find the class device associated with an underlying device before setting or retrieving RAID attributes.

## Dependencies
It includes `linux/transport_class.h` and uses the driver core, `struct device`, list heads, driver data, and `BUG_ON()` assumptions.

## Integration points
SCSI, block, or storage-controller drivers can use this transport class to report RAID metadata to sysfs or other device-model consumers without each driver inventing its own class.

## Risks
Generated accessors assume `attribute_container_find_class_device()` succeeds and trigger `BUG_ON()` otherwise, so callers must only access attributes for devices attached to the RAID class. Resync uses a scaled integer, so display code must interpret `RAID_MAX_RESYNC` correctly.

## Test/build signals
Build storage drivers that attach the RAID class. Runtime signals include class device creation, correct sysfs exposure of level/state/resync, component count reporting, and clean `raid_class_release()` during driver unload.
