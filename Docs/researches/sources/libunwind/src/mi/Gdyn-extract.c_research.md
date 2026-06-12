# Research: sources/libunwind/src/mi/Gdyn-extract.c

## Purpose
- This file exists to copy a dynamic unwind descriptor into public `unw_proc_info_t` form and dispatch format-specific extraction.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Important data structures/types mentioned here: `unw_addr_space_t`, `unw_word_t`, `unw_proc_info_t`, `unw_dyn_info_t`.
- Direct includes: `"libunwind_i.h"`.

## Control Flow
- The file has no standalone runtime function bodies; its effect is mainly through declarations, macros, and compile-time layout constants.

## Dependencies
- Compile-time dependencies come from `"libunwind_i.h"`.

## Integration Points
- It also participates in address-space integration, so accessor tables and caching policy directly affect the behavior seen here.

## Risks
- Some paths intentionally reject the operation with `-UNW_EINVAL`, so callers must tolerate incomplete backend support.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.

