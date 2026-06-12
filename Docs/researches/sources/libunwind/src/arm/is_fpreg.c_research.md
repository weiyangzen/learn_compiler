# Research: sources/libunwind/src/arm/is_fpreg.c

## Purpose
This file classifies which ARM register numbers libunwind should treat as floating-point or coprocessor registers.

## Important APIs/Data Structures
- `unw_is_fpreg(int)` is the only function.
- The implementation compares the incoming register number against architecture-specific enum ranges from the public/private libunwind headers.

## Control Flow
The function is a pure predicate. It returns true when the register number falls in one of the architecture-specific FP or coprocessor ranges and false otherwise.

## Dependencies
- Depends on `libunwind_i.h` for the register-number constants.
- Used by register-access helpers and any code that needs to branch between integer and FP access paths.
- Direct includes in the file: `"libunwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- `Gregs.c`, `Ginit.c`, and resume logic rely on this predicate to decide how to interpret cursor locations.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- If new register ranges are added and not reflected here, callers can silently read/write them through the wrong accessor path.
- The ARM implementation explicitly notes uncertainty about the GP/FP split, so the classification is pragmatic rather than architecturally pure.
- The listed source is 39 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. This predicate is normally covered indirectly by register API tests and any code path that touches FP registers.
