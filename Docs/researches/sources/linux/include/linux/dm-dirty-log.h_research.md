# Research: sources/linux/include/linux/dm-dirty-log.h

## Purpose
This header defines the device-mapper dirty log abstraction used by mirror/replication-style targets to track which regions are synchronized, dirty, or in recovery.

## Important APIs/Data Structures
`region_t` is a `sector_t` region number. `struct dm_dirty_log` holds a registered `dm_dirty_log_type`, private context, and module owner. `struct dm_dirty_log_type` provides constructor/destructor, suspend/resume, region count, status output, clear/mark/query operations, flush, presuspend, and recovery iteration callbacks.

## Control Flow
A log type registers itself, targets create a log by name, then mark regions dirty or clean as I/O and synchronization progress. Recovery uses `get_resync_work()` and `set_region_sync()` to enumerate and complete resynchronization work before flushing persistent state.

## Dependencies
It depends on device-mapper target types, sectors, module lifetime, and kernel list registration.

## Integration Points
The header is consumed by DM mirror-like targets and by dirty log implementations that plug into a named registry through `dm_dirty_log_type_register()`.

## Risks
The log implementation is part of crash consistency. Incorrect flush or region state transitions can lose resync information. Constructors must validate target arguments and region sizing.

## Test/Build Signals
Signals include registering/unregistering log types, DM table creation using a log, suspend/resume cycles, dirty-region replay after restart, and recovery completion accounting.
