# Research: sources/libunwind/src/arm/Gcreate_addr_space.c

## Purpose
This file constructs an ARM `unw_addr_space_t` for non-local unwinding and explicitly disables that path in `UNW_LOCAL_ONLY` builds.

## Important APIs/Data Structures
- `unw_create_addr_space(unw_accessors_t *, int)` is the only exported function.
- `unw_addr_space_t` holds copied accessor callbacks and the endian flag.
- `byte_order_is_valid()` and `UNW_LITTLE_ENDIAN` gate the accepted byte-order values.

## Control Flow
The function returns `NULL` immediately in local-only builds. Otherwise it validates the requested byte order, allocates and zeroes the address-space object, copies the accessor table, sets `big_endian`, and returns the allocated handle.

## Dependencies
- Uses allocator support from the C library (`malloc`, `memset`, and for AArch64 also `<string.h>`).
- Depends on `unwind_i.h` for the address-space definition and byte-order helpers.
- Direct includes in the file: `<stdlib.h>`, `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- This is the constructor counterpart to remote cursor initialization in `Ginit_remote.c`.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Returning `NULL` for both configuration exclusions and allocation failures makes call-site diagnostics dependent on surrounding code.
- Endian handling is architecture-specific and must match remote target memory layout or every accessor becomes misleading.
- The listed source is 59 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. There are no file-local tests here; validation comes from remote-unwind scenarios and address-space construction failures.
