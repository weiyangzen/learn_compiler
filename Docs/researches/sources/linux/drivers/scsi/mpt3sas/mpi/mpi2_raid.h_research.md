# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_raid.h

## Purpose

`mpi2_raid.h` defines the MPI Integrated RAID action interface. It gives host drivers and management utilities the request, reply, and auxiliary payload layouts for creating, deleting, enabling, disabling, expanding, checking, and monitoring firmware-managed RAID volumes and physical disks.

## Important APIs/Data Structures

- `MPI2_RAID_ACTION_REQUEST` is the central command format. It selects an `Action`, identifies a volume by `VolDevHandle` or a physical disk by `PhysDiskNum`, carries an `MPI2_RAID_ACTION_DATA` word/union, and optionally points to additional action data via `MPI2_SGE_SIMPLE_UNION ActionDataSGE`.
- `MPI2_RAID_ACTION_REPLY` returns the action identity, volume/disk identifiers, `IOCStatus`, `IOCLogInfo`, and an `MPI2_RAID_ACTION_REPLY_DATA` union.
- `MPI2_RAID_ACTION_DATA` overlays a raw word with structured payloads for rate changes, start/stop operations, hot spare creation, and device firmware update mode.
- `MPI2_RAID_VOLUME_CREATION_STRUCT` describes a new volume: disk count, volume type, creation flags, settings, rates, maximum LBA, stripe size, name, and a product-sized physical disk array.
- `MPI2_RAID_VOL_INDICATOR` reports progress counters and operation type for background initialization, online capacity expansion, consistency check, resync, or make-data-consistent.
- Compatibility structures model source/candidate handles, flags, compatibility state, and generic media/protocol attributes.

## Control Flow

The practical control flow is action-driven. Host code fills `MPI2_RAID_ACTION_REQUEST`, sets `Action` to one of the RAID action constants, populates `ActionDataWord` or maps an SGE when the action needs a larger structure, sends the request through the MPI command path, then decodes `MPI2_RAID_ACTION_REPLY`. Some actions start long-running firmware work; progress later arrives through reply data such as `RaidVolumeIndicator` or through Integrated RAID events defined in `mpi2_ioc.h`.

## Dependencies

This header uses common MPI scalar aliases and `MPI2_SGE_SIMPLE_UNION`, which is defined by the broader MPI SGE header set rather than locally. Several comments reference configuration-page constants from `mpi2_cnfg.h`, including RAID volume type and volume setting definitions. The request/reply status fields rely on common IOC status definitions from the main MPI protocol headers.

## Integration Points

The RAID action interface integrates with IOC capabilities: hosts should only use it when IOC facts report integrated RAID support. It also integrates with event handling in `mpi2_ioc.h`, particularly IR operation status, IR volume, IR physical disk, and IR configuration change events. Volume creation and compatibility checks also depend on configuration-page knowledge, because page data supplies disk handles, volume types, settings, and device attributes.

## Risks

- `MPI2_RAID_VOL_CREATION_NUM_PHYSDISKS` defaults to `1` but is intended to be customized by the build environment; a mismatch between expected and compiled array size can truncate volume creation data.
- `MPI2_RAID_ACTION_DATA` is a union. The selected interpretation must match the `Action` value or firmware will read incorrect fields.
- Several actions rely on external config-page constants; using the wrong constants or stale values can create volumes with unintended policy.
- Background actions are asynchronous, so treating an initial successful reply as operation completion would be wrong.
- Obsolete or version-gated values, such as MPI v2.5 PI allowance, should be gated by controller capability and MPI version.

## Test/Build Signals

Compile signals include successful resolution of SGE and MPI scalar types. Runtime validation should check that RAID actions return expected IOC statuses, volume creation structures are the intended size, compatibility checks return plausible media/protocol attributes, and IR event handling observes progress or state changes after start/stop actions. Management-path tests should cover malformed or unsupported actions to ensure failures are reported rather than misinterpreted as successful state changes.
