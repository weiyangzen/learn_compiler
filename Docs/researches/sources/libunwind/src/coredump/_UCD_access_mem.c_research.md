# Research: sources/libunwind/src/coredump/_UCD_access_mem.c

## Purpose
Implements the coredump address-space memory read accessor used by libunwind when unwinding from a core file. It translates a virtual address into either a mapped backing file read or an on-disk core-file read.

## Important APIs/Data Structures
`_UCD_access_mem()` is the only exported routine here. It consumes `struct UCD_info`, iterates `coredump_phdr_t` entries, and optionally consults `ucd_file_table_t`/`ucd_file_t` for backing ELF images.

## Control Flow
The function rejects writes immediately. For each program header it first checks whether a backing file was associated with the segment; if so, it computes an in-file offset and copies directly from the mapped backing image. If no backing file covers the address, it falls back to locating the address inside a `PT_LOAD`-style core segment, seeks in the core file descriptor, and reads one machine word. If no segment matches, it reports an unmapped-address failure.

## Dependencies
Depends on `_UCD_internal.h` for `UCD_info`, on `_UCD_lib.h` for libc/syscall helpers, and on `ucd_file_table.h` for backing-file lookup.

## Integration Points
Registered as the `.access_mem` callback in `_UCD_accessors`. It supports DWARF parsing, signal-frame detection, and any target-specific code that reads words through the libunwind accessor interface.

## Risks
Address-range arithmetic uses `addr + sizeof(*val) - 1`, so malformed high addresses could overflow. Behavior also assumes the backing-file mapping accurately matches the core segment layout.

## Test/Build Signals
Build-time coverage is implied by successful compilation of the coredump library. Runtime confidence should come from tests that unwind through core-backed executable and shared-library text plus partial `PT_LOAD` segments.
