# Research: sources/libunwind/src/coredump/_UCD_create.c

## Purpose
Constructs the main `UCD_info` object from an ELF core file, including program headers, thread state, and file-mapping metadata.

## Important APIs/Data Structures
Primary entry point is `_UCD_create()`. The file also exposes `_UCD_get_num_threads()`, `_UCD_select_thread()`, `_UCD_get_pid()`, and `_UCD_get_cursig()`. Core state is stored in `struct UCD_info`, `coredump_phdr_t[]`, and `struct UCD_thread_info[]`.

## Control Flow
`_UCD_create()` allocates zeroed state, opens the file, reads the ELF header, validates magic/class/endian/size, reads and normalizes program headers into `coredump_phdr_t`, then calls `_UCD_get_threadinfo()`, initializes the backing-file table, and calls `_UCD_get_mapinfo()`. It logs `PT_LOAD` summaries, selects thread 0 as the default active thread, and tears everything down on any fatal error through `_UCD_destroy()`.

## Dependencies
Depends on ELF headers, procfs thread-note structures, `_UCD_internal.h`, `_UCD_lib.h`, the thread-note parser, and the file-table subsystem.

## Integration Points
This is the lifecycle entry for coredump unwinding. Every later accessor uses the `UCD_info` object it builds, and thread-selection helpers update the currently visible `prstatus`/`fpregset`.

## Risks
Error handling is centralized but not all intermediate failures are equally fatal; for example, map-table initialization logs an error but continues briefly. The code also has limited ELF header sanity checks for 64-bit files.

## Test/Build Signals
Key runtime signals are successful creation on 32-bit and 64-bit ELF cores, correct thread counting, correct PID/current-signal extraction, and graceful rejection of non-ELF or endian-incompatible inputs.
