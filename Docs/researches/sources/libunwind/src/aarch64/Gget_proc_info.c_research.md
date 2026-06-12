# Research: sources/libunwind/src/aarch64/Gget_proc_info.c

## Purpose
This file implements the AArch64 `unw_get_proc_info()` entry point by materializing procedure metadata from the embedded DWARF cursor.

## Important APIs/Data Structures
- `unw_get_proc_info(unw_cursor_t *, unw_proc_info_t *)` is the public API.
- `struct cursor` contributes the embedded `dwarf_cursor` and cached `pi` record.
- `dwarf_make_proc_info()` populates `c->dwarf.pi` before it is copied out.

## Control Flow
The function casts the cursor, asks the DWARF backend to make procedure info for the current frame, returns any negative error directly, and on success copies the cached `c->dwarf.pi` into the caller buffer.

## Dependencies
- Depends on `unwind_i.h` for the architecture cursor definition.
- Depends on shared DWARF proc-info generation rather than decoding unwind metadata locally.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- This is part of the public libunwind cursor API and is typically used after successful initialization and stepping.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- The file trusts the cursor to already point at a valid frame; stale or partially initialized cursors will produce backend errors.
- Any mismatch between cached DWARF state and caller expectations surfaces here as seemingly simple copy-out failures.
- The listed source is 39 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. Coverage is typically indirect through public proc-info API tests and general unwind regression runs.
