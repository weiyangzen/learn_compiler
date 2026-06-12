# Research: sources/linux/include/linux/mdev.h

## Purpose
Declares mediated device (`mdev`) interfaces used by parent devices to expose partitioned or virtualized child devices, commonly for VFIO assignment.

## Important APIs/Data Structures
- `struct mdev_device` is the mediated child device abstraction.
- `struct mdev_driver` wraps a device driver with probe/remove callbacks and matching IDs.
- Parent/child helper APIs retrieve parent devices, UUIDs, driver data, and parent-private data.
- Registration APIs expose parent operations and mdev drivers to the mdev bus.

## Control Flow
A physical parent registers supported mdev types and operations. Userspace creates an mdev instance identified by UUID, the mdev core creates an `mdev_device`, and an `mdev_driver` probes it. Removal reverses the binding and releases parent resources.

## Dependencies
Uses the Linux device model, UUID handling, and module/device-table support. It integrates with config-dependent mdev core implementation outside this header.

## Integration Points
Primary integration is with VFIO and hardware drivers that virtualize device resources. The header forms the contract between parent resource managers and mediated child drivers.

## Risks
Parent drivers must enforce isolation, lifetime, and resource accounting; the header only exposes object relationships. UUID uniqueness and device data ownership are important for userspace-visible identity. Incorrect remove ordering can leave assigned resources active.

## Test/Build Signals
Build signals include parent and mdev bus drivers compiling. Runtime validation should cover create/remove, UUID lookup, driver probe/remove, parent private-data access, and VFIO assignment paths.
