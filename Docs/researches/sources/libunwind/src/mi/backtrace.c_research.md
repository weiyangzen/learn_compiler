# Research: sources/libunwind/src/mi/backtrace.c

## Purpose
- This file exists to implement public backtrace helpers on top of local cursor initialization and stepping.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `slow_backtrace`, `unw_backtrace`, `unw_backtrace2`.
- Important data structures/types mentioned here: `unw_context_t`, `unw_cursor_t`, `unw_word_t`.
- Direct includes: `<libunwind.h>`, `<libunwind_i.h>`, `<string.h>`.

## Control Flow
- `slow_backtrace` coordinates `unw_init_local2`, `unw_step`, `unw_get_reg` and uses if x3, while x1.
- `unw_backtrace` coordinates `tdep_getcontext_trace`, `unw_init_local`, `tdep_trace`, `unw_getcontext`, `slow_backtrace` and uses if x2.
- `unw_backtrace2` coordinates `unw_backtrace`, `unw_init_local2`, `unw_get_reg`, `tdep_trace`, `slow_backtrace` and uses if x5.

## Dependencies
- Compile-time dependencies come from `<libunwind.h>`, `<libunwind_i.h>`, `<string.h>`.
- Runtime helper dependencies visible in this file include `unw_init_local2`, `unw_step`, `unw_get_reg`, `tdep_getcontext_trace`, `unw_init_local`, `tdep_trace`, `unw_getcontext`, `slow_backtrace`, `unw_backtrace`.

## Integration Points
- Public or externally reachable entry points in this file: `slow_backtrace`, `unw_backtrace`, `unw_backtrace2`.

## Risks
- The code is thin and mostly delegates elsewhere, so its main risk is behavioral drift when paired helpers or accessors change without corresponding updates here.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.
- User-visible signal: this file sits directly on public backtrace APIs, so regressions appear as truncated or incorrect frame lists.

