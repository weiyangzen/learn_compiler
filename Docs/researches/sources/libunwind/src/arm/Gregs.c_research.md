# Research: sources/libunwind/src/arm/Gregs.c

## Purpose
This file implements the ARM target-dependent helpers that read and write integer and floating-point registers for a cursor.

## Important APIs/Data Structures
- `tdep_access_reg()` and `tdep_access_fpreg()` are the key helpers implemented here.
- `struct cursor` and its `dwarf.loc[]` table decide where each register currently lives.
- The code relies on DWARF helpers such as `dwarf_get()`, `dwarf_put()`, `dwarf_getfp()`, and `dwarf_putfp()`.

## Control Flow
The integer-register path selects an appropriate DWARF location for the requested register, including special handling for pseudo or lazily materialized values, then performs either a read or write through the DWARF accessors. The FP path does the same for floating-point register locations using FP-specific helpers.

## Dependencies
- Depends on `unwind_i.h` and, for AArch64, also `dwarf_i.h` for low-level accessor helpers.
- Depends on register classification from `unw_is_fpreg()` and symbolic names from `unw_regname()` for diagnostics.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`, `tdep_access_fpreg`.

## Integration Points
- These helpers back public register APIs and are also used by resume and trace paths that need concrete register values.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The file sits at the seam between architecture register enums and DWARF location encoding, so enum drift or pseudo-register mishandling is high impact.
- Write paths are especially sensitive because they can mutate live unwind state before a resume attempt.
- The listed source is 112 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Register access usually gets exercised indirectly by unwind, resume, and debugger-facing API tests.
