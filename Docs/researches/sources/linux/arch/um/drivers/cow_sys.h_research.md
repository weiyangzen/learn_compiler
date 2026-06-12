# Research: sources/linux/arch/um/drivers/cow_sys.h

## Purpose
Adapter layer that maps generic COW helper expectations onto UML allocator and OS wrapper routines.

## Important APIs/data structures
Inline wrappers such as `cow_malloc`, `cow_free`, `cow_strdup`, `cow_seek_file`, `cow_file_size`, and `cow_write_file` plus `cow_printf` macro indirection.

## Control flow
There is no standalone runtime flow; `cow_user.c` includes this header and calls the wrappers so the same logic stays decoupled from raw libc symbols.

## Dependencies
Depends on `kern_util.h`, `os.h`, and `um_malloc.h`.

## Integration points
This is the shim that lets `cow_user.c` behave like reusable library code while still participating in UML's memory and file APIs.

## Risks
Thin wrappers are easy to overlook, but they define ownership and error-domain conventions for the whole COW helper layer.

## Test/build signals
Compilation and correct COW file creation/validation are the main signals.
