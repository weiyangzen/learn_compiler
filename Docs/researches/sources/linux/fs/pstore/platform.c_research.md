# Research: sources/linux/fs/pstore/platform.c

## Purpose
`platform.c` is the pstore core registration and frontend dispatcher. It accepts one backend, registers enabled pstore frontends, captures kernel log dumps, handles compression/decompression, and feeds recovered records into the pstore filesystem.

## Important APIs/Data Structures
Key APIs are `pstore_register()`, `pstore_unregister()`, `pstore_type_to_name()`, `pstore_name_to_type()`, `pstore_record_init()`, `pstore_get_backend_records()`, and `pstore_set_kmsg_bytes()`. Global state includes `psinfo`, `backend`, `kmsg_bytes`, compression buffers, `pstore_dumper`, `pstore_console`, update timer/work items, and `psinfo_lock`.

## Control Flow
`pstore_register()` validates backend flags and callbacks, installs write-user compatibility if needed, initializes locks, optionally allocates compression buffers, scans existing records, and registers kmsg, console, ftrace, and pmsg frontends according to backend flags. `pstore_dump()` is called by kmsg dumping; it snapshots up to `kmsg_bytes`, optionally deflates the text, writes one or more records, and schedules a delayed rescan after oopses. `pstore_get_backend_records()` opens the backend, repeatedly reads records, decompresses compressed dmesg records, and creates pstore files. Unregistration tears down frontends, timer/work, filesystem records, compression buffers, and the active backend pointer.

## Dependencies
The file depends on kmsg dump, console registration, zlib, workqueues/timers, vmalloc, module parameters, user-copy helpers, and the internal pstore filesystem/frontends.

## Integration Points
Backends call `pstore_register()` with a `struct pstore_info`. The filesystem calls back through `pstore_get_backend_records()` and `pstore_put_backend_records()`. Optional ftrace and pmsg frontends are registered through `internal.h` helpers.

## Risks
Crash-path locking is delicate: panic, emergency, and NMI paths avoid blocking by trylocking `buf_lock`. Compression must fail open to uncompressed storage. Only one backend can be active, and backend selection via the `backend` module parameter can reject later registrations.

## Test/Build Signals
Runtime signals include a single registered backend log line, kmsg records after panic/oops, decompressed `.enc.z` files appearing as readable dmesg, console/pmsg/ftrace registration only when flags are present, and clean unregistration removing files from the mounted pstore tree.
