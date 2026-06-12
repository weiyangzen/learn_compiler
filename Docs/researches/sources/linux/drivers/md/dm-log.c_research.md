# Research: sources/linux/drivers/md/dm-log.c

## Purpose
`dm-log.c` provides the core Device Mapper dirty-region log registry plus built-in `core` and `disk` dirty-log implementations for mirror targets. Dirty logs track clean, dirty, syncing, and recovering regions so mirrors know what needs resynchronization.

## Important APIs/Data Structures
The registry exports `dm_dirty_log_type_register()`, `dm_dirty_log_type_unregister()`, `dm_dirty_log_create()`, and `dm_dirty_log_destroy()`. `struct log_c` is the built-in log context, containing region geometry, clean/sync/recovering bitsets, sync mode, and disk-log metadata fields. `struct log_header_disk` and `struct log_header_core` describe the persistent disk-log header. `_core_type` and `_disk_type` are registered `dm_dirty_log_type` instances.

## Control Flow
The registry looks up log types under `_lock`, tries module autoloading by name, and pins modules while logs exist. `create_log_context()` parses region size and optional `sync`/`nosync`, allocates bitsets, and optionally prepares a disk-log buffer and `dm_io` client. The core log keeps all state in memory. The disk log reads a header on resume, initializes or validates metadata, copies clean bits to sync bits, writes the updated header, and flushes when dirty state requires persistence. Region callbacks mark regions dirty, clear them clean, find unsynced work, and update sync counts.

## Dependencies
This file depends on the Device Mapper dirty-log API, module loading, bit operations, vmalloc, `dm_io`, block flush support, and DM table events. Disk mode depends on a separate log block device opened by `dm_get_device()`.

## Integration Points
Mirror targets create logs by type name through `dm_dirty_log_create()` and interact only through the dirty-log callback table. `disk` logs use the target's flush callback before declaring regions clean on persistent media. Module init registers both built-in types and module exit unregisters them.

## Risks
If disk-log reads fail, the code conservatively assumes all regions are out of sync, but still must avoid uninitialized bitset state. A failed flush after cleaning forces all regions dirty because exact persistent state cannot be trusted. Region count is capped at `UINT_MAX`, and region size must be a power of two between 2 sectors and target length. The recovering bitset is noted as excessive in source comments and increases memory footprint.

## Test/Build Signals
Build should expose dirty-log symbols and register `core` and `disk`. Runtime checks include mirror creation with `core`, `disk`, `sync`, and `nosync`; disk-log recovery after reload; status output showing disk device states `A`, `D`, or `F`; resync work allocation; and failure injection for disk-log read/write/flush paths.
