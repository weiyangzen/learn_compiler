# Research: sources/libunwind/src/arm/unwind_i.h

## Purpose
This header is the private ARM glue layer between the public architecture header and libunwind internals. It centralizes target macros, register conventions, helper declarations, and cursor-related definitions used across the architecture directory.

## Important APIs/Data Structures
- It includes the public architecture header (`<libunwind-aarch64.h>` or `<libunwind-arm.h>`) plus `libunwind_i.h`.
- It defines target-private macros such as lock aliases, register constants, and low-level access helpers.
- It declares architecture-local helpers that cross translation-unit boundaries, including resume support and accessor macros.

## Control Flow
As a header, it has no runtime flow. Its main job is to make every source file in the directory agree on cursor layout, register-number meaning, and helper naming before those files compile their runtime logic.

## Dependencies
- Depends on the public architecture-specific libunwind header and the core private `libunwind_i.h` definitions.
- Is included by nearly every `.c` file in the same architecture directory.
- Direct includes in the file: `<stdint.h>`, `<libunwind-arm.h>`, `"libunwind_i.h"`.

## Integration Points
- This is the main compile-time integration point for the architecture port because it unifies shared declarations across init, step, reg, trace, and resume code.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Header drift here fans out across the entire architecture port and can manifest as either compile failures or subtle ABI mismatches.
- Because macros hide target-specific access rules, bugs in helper definitions can be difficult to localize.
- The listed source is 62 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. The build itself is the strongest signal for this header, since almost every translation unit in the port depends on it.
