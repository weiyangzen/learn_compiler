# Research: sources/libunwind/src/arm/Gresume.c

## Purpose
This file restores machine state from a ARM cursor and continues execution, including special handling for signal frames.

## Important APIs/Data Structures
- `unw_resume(unw_cursor_t *)` is the public API.
- `arm_local_resume()` (architecture-local callback) restores signal-context or normal local state when the cursor belongs to the local address space.
- `establish_machine_state()` copies register values from the cursor into the saved context before the final hand-off.

## Control Flow
The file first reconstructs machine state into the saved context, then chooses between local resume logic and the address-space `resume` callback. For signal frames it restores the saved signal-context metadata and uses architecture-specific control transfer rules; otherwise it resumes through the normal accessor pathway.

## Dependencies
- Depends on `unwind_i.h`, generated offsets, and architecture-specific context layout.
- Depends on register access helpers and the cursor fields populated by stepping and signal-frame handlers.
- Direct includes in the file: `"unwind_i.h"`, `"offsets.h"`.
- Locally defined functions or helpers include: `files`, `establish_machine_state`, `unw_resume`.

## Integration Points
- This is the terminal operation for cursors prepared by `Ginit*`, updated by `Gstep.c`, and possibly annotated by signal-frame detection.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Resume bugs are process-control bugs: incorrect offsets or register copies can crash immediately or resume into the wrong location.
- Signal-frame handling must stay consistent with `Gstep.c` and the OS-specific context layouts or the saved return path will be corrupt.
- The listed source is 154 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. There is no standalone test in this file; practical confidence comes from end-to-end resume and signal-unwind tests.
