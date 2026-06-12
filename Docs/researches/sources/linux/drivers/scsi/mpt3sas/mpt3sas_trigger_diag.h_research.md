# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.h

## Purpose
Defines the binary diagnostic trigger ABI used by MPT3SAS sysfs/configuration paths and trigger runtime code. The structures describe which conditions should release diagnostic trace buffers and what event data is reported when a trigger fires.

## Important APIs/Data Structures
Constants include `NUM_VALID_ENTRIES`, trigger type IDs `MPT3SAS_TRIGGER_MASTER`, `MPT3SAS_TRIGGER_EVENT`, `MPT3SAS_TRIGGER_SCSI`, `MPT3SAS_TRIGGER_MPI`, sysfs file names, master trigger bitmasks, and fake event code `MPI3_EVENT_DIAGNOSTIC_TRIGGER_FIRED`. Structures include `SL_WH_MASTER_TRIGGER_T`, `SL_WH_EVENT_TRIGGER_T`, `SL_WH_EVENT_TRIGGERS_T`, `SL_WH_SCSI_TRIGGER_T`, `SL_WH_SCSI_TRIGGERS_T`, `SL_WH_MPI_TRIGGER_T`, `SL_WH_MPI_TRIGGERS_T`, and `SL_WH_TRIGGERS_EVENT_DATA_T`.

## Control Flow
This header has no executable control flow. It constrains how control files and runtime trigger functions exchange trigger lists: each multi-entry structure starts with `ValidEntries`, followed by up to 20 fixed-size entries, and fired events report one trigger type plus a union payload.

## Dependencies
Uses integer aliases such as `U8` and fixed-width integer types expected from included mpt3sas/MPI headers. Consumers must include it in a context where those aliases are already defined.

## Integration Points
The structures are stored in `struct MPT3SAS_ADAPTER`, transferred through diagnostic trigger sysfs files, interpreted by `mpt3sas_trigger_diag.c`, and copied into diagnostic release/event records.

## Risks
The structures are binary ABI data, so field order, size, and fixed entry count are compatibility-sensitive. `ValidEntries` must be bounded by `NUM_VALID_ENTRIES` by callers. Wildcard sentinel values such as SCSI `0xFF` and MPI loginfo `0xFFFFFFFF` need consistent interpretation across parser and runtime code.

## Test/Build Signals
Build checks should confirm this header is included after type definitions for `U8`. Runtime or ABI tests should verify sysfs get/set sizes, entry bounds, trigger type values, wildcard behavior, and event payload decoding by diagnostic tools.
