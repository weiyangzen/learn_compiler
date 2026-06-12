# Research: sources/libunwind/src/s390x/Gget_proc_info.c

## Purpose
Returns procedure-info metadata for an S390X cursor, preferring DWARF data but synthesizing a minimal range when metadata is missing.

## Important APIs/Data Structures
Main API is `unw_get_proc_info(unw_cursor_t *cursor, unw_proc_info_t *pi)`. Important state is `c->dwarf.pi` and `c->dwarf.ip`.

## Control Flow
Calls `dwarf_make_proc_info(&c->dwarf)`. On success it copies `c->dwarf.pi`. On failure it zeroes `*pi` and synthesizes a minimal range from the current IP to `ip + 1`.

## Dependencies
Depends on `unwind_i.h` and common DWARF proc-info helpers.

## Integration Points
Lets S390X callers continue unwinding even when startup/trampoline frames lack proper unwind metadata.

## Risks
Main risk is that the fallback range is only a minimal placeholder, not a true function extent.

## Test/Build Signals
Runtime signal is usable proc-info results for both metadata-rich and metadata-poor S390X frames.
