# Research: sources/linux/include/linux/pstore.h

## Purpose
Defines the generic persistent storage interface used to preserve crash logs and related records across reboots.

## Important APIs/Data Structures
Important types are `enum pstore_type_id`, `struct pstore_record`, `struct pstore_info`, and `struct pstore_ftrace_record`. APIs include `pstore_type_to_name()`, `pstore_name_to_type()`, `pstore_register()`, and `pstore_unregister()`.

## Control Flow
Backends register `pstore_info` with callbacks for open/read/close/write/write_user/erase. Frontends create `pstore_record` instances for dmesg, console, ftrace, pmsg, and platform records. Ftrace helpers encode CPU number either into IP or timestamp depending on architecture/CPU count.

## Dependencies
Includes compiler, errno, kmsg dump, mutex, spinlock, time, and type headers.

## Integration Points
pstorefs, crash dumpers, console/pmsg/ftrace frontends, EFI/ram/blk/zone backends, and kmsg dump handling use this contract.

## Risks
Record type IDs are ABI-like and must not be remapped. Crash paths cannot rely on allocation or blocking behavior. Backends must copy buffers before returning from write callbacks.

## Test/Build Signals
pstore backend registration tests, panic/oops dump tests, pstorefs read/erase tests, and ftrace CPU encode/decode checks are useful.
