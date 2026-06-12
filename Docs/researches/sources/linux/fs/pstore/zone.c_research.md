# Research: sources/linux/fs/pstore/zone.c

## Purpose
`zone.c` implements the generic pstore zoned storage layer used by pstore/blk. It stages pstore frontends into fixed-size memory zones and flushes/recoveries those zones against a contiguous backend storage area.

## Important APIs/Data Structures
Public APIs are `register_pstore_zone()` and `unregister_pstore_zone()`. Core structures are `struct psz_buffer`, `struct psz_kmsg_header`, `struct pstore_zone`, and `struct psz_context`. The context tracks kmsg, pmsg, console, and ftrace zones, counters, recovery state, panic state, the backend `pstore_zone_info`, and a `struct pstore_info`.

## Control Flow
Registration validates total and per-record sizes, allocates pmsg/console/ftrace/kmsg zones, prepares the dmesg buffer, sets pstore flags, and registers with pstore core. Reads first run `psz_recovery()`, which recovers kmsg metadata/data and old circular buffers from storage. Writes dispatch by type: panic dmesg sets `on_panic`, kmsg writes allocate a fresh buffer, fill a kmsg header, try zones in ring order, and flush all dirty zones on panic; console/pmsg/ftrace writes append circularly. Dirty writes are retried by delayed work when backend writes return busy. Erase clears matching kmsg records or frees recovered old buffers and writes metadata.

## Dependencies
The file depends on pstore core, delayed work, backend `pstore_zone_info` read/write/panic_write/erase callbacks, SMP CPU IDs for ftrace zones, and kernel memory allocation.

## Integration Points
`blk.c` registers a `pstore_zone_info` with this layer. `platform.c` then sees the layer as a normal pstore backend through `pstore_register()`. Ftrace log combination uses `pstore_ftrace_combine_log()`.

## Risks
Recovery and dirty flushing are complex because writes may fail, panic writes may use a different callback, and old records must not be destroyed before recovery. Size alignment is enforced at registration. Kmsg ring counters, panic/oops counters, and offset recalculation must remain consistent or recovered files can be lost or misordered.

## Test/Build Signals
Build requires `CONFIG_PSTORE_ZONE`. Runtime signals include accepted/rejected zone size validation, recovery setting `recovered`, visible kmsg/pmsg/console/ftrace files, dirty-zone delayed flush retries, panic writes using `panic_write` when available, and clean unregister flushing pending zones.
