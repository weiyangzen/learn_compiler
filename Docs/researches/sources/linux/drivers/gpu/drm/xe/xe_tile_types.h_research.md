# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_types.h

## Purpose
Defines `struct xe_tile`, the driver’s tile-level hardware and software state container.

## Important APIs/Data Structures
`struct xe_tile` stores device backpointer, tile id, primary/media GTs, tile MMIO, memory resources, PF/VF SR-IOV tile data, memory IRQ state, CSC work, PCODE lock, migration helper, sysfs/debugfs dentries, and MERT data. `tile_to_xe()` maps const and non-const tile pointers back to the Xe device.

## Control Flow
Device probe fills tile fields in phases; later GT, memory, SR-IOV, debugfs, sysfs, interrupt, migration, and PCODE paths share the same tile object.

## Dependencies
Depends on mutex/workqueue types and subsystem type headers for LMTT, memirq, MERT, MMIO, and tile SR-IOV VF state.

## Integration Points
This type is central to multi-tile operation and appears in almost every tile, GT, memory, and virtualization boundary.

## Risks
The SR-IOV field is a PF/VF union, so mode checks are required before accessing either side. Many pointers are initialized in different probe phases, so consumers must respect init ordering.

## Test/Build Signals
Build coverage is broad. Runtime coverage should include single/multi-tile, media-GT present/absent, PF/VF union users, sysfs/debugfs setup, and migration resources.
