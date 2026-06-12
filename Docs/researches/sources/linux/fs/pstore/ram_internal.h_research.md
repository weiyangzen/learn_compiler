# Research: sources/linux/fs/pstore/ram_internal.h

## Purpose
`ram_internal.h` defines the private persistent RAM zone interface shared by `ram.c` and `ram_core.c`.

## Important APIs/Data Structures
It defines `PRZ_FLAG_NO_LOCK` and `PRZ_FLAG_ZAP_OLD`, plus `struct persistent_ram_zone`. The structure stores physical and virtual mapping details, label/type/flags, circular buffer metadata, ECC buffers and Reed-Solomon control, correction counters, and saved `old_log` content.

## Control Flow
The header has no runtime control flow; it defines the contract that `ram_core.c` implements and `ram.c` consumes. The flags influence runtime behavior: no-lock zones skip the buffer spinlock for paths like per-CPU ftrace, while zap-old zones wipe copied old data after boot-time recovery.

## Dependencies
It includes `linux/pstore_ram.h` for persistent RAM platform/ECC definitions and references pstore record type IDs, physical addresses, spinlocks, and Reed-Solomon control pointers.

## Integration Points
`ram.c` allocates arrays of `persistent_ram_zone` pointers for each pstore frontend and calls the declared helpers to write, read old data, append ECC notices, zap zones, and free zones. `ram_core.c` owns the implementation and memory mapping details.

## Risks
Any layout or semantic change to `struct persistent_ram_zone` affects both the persistent RAM core and the backend. The distinction between current buffer and `old_log` is important: pstore exposes recovered data from `old_log`, not necessarily the live circular buffer.

## Test/Build Signals
Build signals include successful compilation of `ram.o` and `ram_core.o` as `ramoops.o`. Runtime signals include no-lock ftrace zones working without lock recursion, zap-old single-use zones clearing after recovery, and ECC state being reflected in pstore file tails.
