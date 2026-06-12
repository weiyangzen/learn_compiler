# Research: sources/libunwind/src/mips/Gstep.c

## Purpose
- This file exists to advance the unwind cursor to the caller frame using signal-frame handling and/or DWARF stepping.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `mips_handle_signal_frame`, `is_valid_fp_val`, `_step_n64`, `unw_step`.
- Important data structures/types mentioned here: `struct cursor`, `struct dwarf_loc`, `unw_cursor_t`, `unw_word_t`.
- Direct includes: `"unwind_i.h"`, `"offsets.h"`.

## Control Flow
- `mips_handle_signal_frame` coordinates `unw_is_signal_frame`, `tdep_big_endian`, `dwarf_get`, `Debug` and uses if x4, switch x1, for x1.
- `is_valid_fp_val` is mostly self-contained.
- `_step_n64` coordinates `dwarf_get`, `Debug`, `is_valid_fp_val` and uses if x8.
- `unw_step` coordinates `mips_handle_signal_frame`, `dwarf_step`, `_step_n64` and uses if x4.

## Dependencies
- Compile-time dependencies come from `"unwind_i.h"`, `"offsets.h"`.
- Runtime helper dependencies visible in this file include `unw_is_signal_frame`, `tdep_big_endian`, `dwarf_get`, `Debug`, `is_valid_fp_val`, `mips_handle_signal_frame`, `dwarf_step`, `_step_n64`.

## Integration Points
- Public or externally reachable entry points in this file: `mips_handle_signal_frame`, `is_valid_fp_val`, `unw_step`.
- The file plugs into libunwind’s DWARF engine, either by seeding cursor state, delegating stepping, or translating DWARF metadata into public APIs.

## Risks
- Correctness depends on hard-coded ABI and OS layout assumptions; kernel or libc layout drift would break unwinding or context restore.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Runtime signal: debug logging hooks are present, which helps validate control flow in instrumented builds.

