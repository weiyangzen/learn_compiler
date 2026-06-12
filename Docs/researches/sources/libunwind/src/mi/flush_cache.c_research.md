# Research: sources/libunwind/src/mi/flush_cache.c

## Purpose
- This file exists to invalidate per-address-space caches, debug-frame mappings, and dynamic-info cache keys.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `unw_flush_cache`.
- Important data structures/types mentioned here: `struct unw_debug_frame_list`, `unw_addr_space_t`, `unw_word_t`.
- Direct includes: `"libunwind_i.h"`, `<stdatomic.h>`.

## Control Flow
- `unw_flush_cache` coordinates `munmap`, `atomic_fetch_add` and uses if x2, while x1.

## Dependencies
- Compile-time dependencies come from `"libunwind_i.h"`, `<stdatomic.h>`.
- Runtime helper dependencies visible in this file include `munmap`, `atomic_fetch_add`.

## Integration Points
- Public or externally reachable entry points in this file: `unw_flush_cache`.
- It also participates in address-space integration, so accessor tables and caching policy directly affect the behavior seen here.

## Risks
- Shared global or cache state is synchronized manually; races here would affect all unwind clients in-process.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.

