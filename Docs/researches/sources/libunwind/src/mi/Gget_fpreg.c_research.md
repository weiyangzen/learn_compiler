# Research: sources/libunwind/src/mi/Gget_fpreg.c

## Purpose
- This file exists to read a floating-point register from a cursor via target-dependent accessors.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `unw_get_fpreg`.
- Important data structures/types mentioned here: `struct cursor`, `unw_cursor_t`, `unw_fpreg_t`.
- Direct includes: `"libunwind_i.h"`.

## Control Flow
- `unw_get_fpreg` coordinates `tdep_access_fpreg`.

## Dependencies
- Compile-time dependencies come from `"libunwind_i.h"`.
- Runtime helper dependencies visible in this file include `tdep_access_fpreg`.

## Integration Points
- Public or externally reachable entry points in this file: `unw_get_fpreg`.

## Risks
- The code is thin and mostly delegates elsewhere, so its main risk is behavioral drift when paired helpers or accessors change without corresponding updates here.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.

