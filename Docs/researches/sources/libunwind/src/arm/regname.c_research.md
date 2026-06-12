# Research: sources/libunwind/src/arm/regname.c

## Purpose
This file maps ARM register numbers to stable human-readable names for diagnostics and public helper APIs.

## Important APIs/Data Structures
- A static `regname[]` table stores the string mapping.
- `unw_regname(...)` exposes the lookup logic to callers.
- The table layout mirrors the architecture-specific register-number enums.

## Control Flow
The file initializes the name table in enum order, leaving unsupported or unnamed slots as null entries. The exported helper returns the matching string for a valid register number and typically falls back or returns a null/placeholder result for out-of-range values.

## Dependencies
- Depends on `unwind_i.h` for the register-number namespace and helper declarations.
- Used by debug prints and any public API surface that exposes symbolic register names.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `unw_regname`.

## Integration Points
- `Gregs.c`, `Ginit.c`, and other debug-heavy code paths use these names in tracing output.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The table must stay perfectly aligned with register-number enums or diagnostics become misleading.
- Null gaps are intentional but can surprise callers that assume every enum value has a printable name.
- The listed source is 90 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Coverage is indirect through debug output and public register-name lookups rather than a dedicated test binary.
