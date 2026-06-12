# Research: sources/libunwind/src/arm/Gget_save_loc.c

## Purpose
This file translates the current ARM cursor state into `unw_save_loc_t` answers for register-save queries.

## Important APIs/Data Structures
- `unw_get_save_loc(unw_cursor_t *, int, unw_save_loc_t *)` is the public API.
- `struct cursor` exposes the DWARF register-location table consulted by the switch logic.
- `dwarf_loc_t` and the save-location encoding macros determine whether a register was saved in memory, left in a register, or is unavailable.

## Control Flow
The function switches over architecture register numbers, chooses the matching DWARF location entry, and then converts that location into the libunwind save-location format returned through `sloc`. Unsupported registers or unusable locations become error returns or null save locations depending on the path taken.

## Dependencies
- Depends on `unwind_i.h` for register enums, cursor layout, and save-location helpers.
- Depends on the register-location table having already been populated by initialization or a prior unwind step.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- This API is read-only, but it is tightly coupled to `Ginit*`, `Gstep.c`, and the DWARF backend because those files determine where each register is considered saved.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Save-location answers are only as accurate as the current frame metadata; fallback frame parsing can reduce precision.
- Architecture-specific switch tables must stay aligned with register enums or callers will see misleading answers for high-numbered registers.
- The listed source is 100 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Expect this path to be exercised indirectly by tests that inspect frame register preservation rather than through a dedicated standalone binary.
