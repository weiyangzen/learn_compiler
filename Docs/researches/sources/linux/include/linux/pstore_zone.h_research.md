# Research: sources/linux/include/linux/pstore_zone.h

## Purpose
Defines the zone-based pstore backend abstraction for storage split into kmsg, pmsg, console, and ftrace zones.

## Important APIs/Data Structures
Function pointer types define read, write, erase, and panic-write operations. `struct pstore_zone_info` contains backend identity, total size, per-zone sizes, maximum kmsg reason, and operation callbacks. APIs are `register_pstore_zone()` and `unregister_pstore_zone()`.

## Control Flow
Backends register zone information and callbacks. Generic pstore/zone code calls normal `write` or panic-only `panic_write`, treats `-EBUSY` as retry and `-ENOMSG` as try-next-zone for writes, and invokes read/erase by storage-relative offset.

## Dependencies
Depends on `linux/types.h`; references modules and kmsg dump reasons through included users.

## Integration Points
pstore block and other zone-backed persistent storage drivers use this common contract.

## Risks
The comments require total size greater than and aligned to 4096 and zone sizes aligned to 512 bytes when nonzero. Panic writes must avoid unsafe operations.

## Test/Build Signals
Registration tests, zone alignment validation, normal and panic write path tests, and erase/read round trips are useful.
