# Research: sources/libunwind/src/arm/Gstash_frame.c

## Purpose
This file snapshots ARM frame information out of the DWARF cursor into the architecture-specific `frame_info` cache stored on the public cursor.

## Important APIs/Data Structures
- `tdep_stash_frame(struct dwarf_cursor *, struct dwarf_reg_state *)` is the only function in the file.
- `struct cursor` and `unw_tdep_frame_t` are the important data structures.
- The input `dwarf_reg_state` carries decoded unwind information that is copied into the cached frame record.

## Control Flow
The helper converts the DWARF cursor back to the enclosing libunwind cursor, takes the address of `frame_info`, and copies or derives the fields the target trace/cache logic wants to retain for later reuse.

## Dependencies
- Depends on `unwind_i.h` for cursor and frame-record declarations.
- Depends on the DWARF backend already having produced a coherent register-state description.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- `Gtrace.c` is the main consumer of the cached frame data produced here.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The stash format is an internal cache contract, so stale or incomplete fields can quietly poison fast-trace results.
- Any future frame-type expansion has to update both the producer here and the consumers that interpret the cached record.
- The listed source is 99 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Coverage is indirect through tracing and frame-cache reuse rather than a dedicated unit test.
