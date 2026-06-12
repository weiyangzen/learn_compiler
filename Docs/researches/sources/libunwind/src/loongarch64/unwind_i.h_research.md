# Research: sources/libunwind/src/loongarch64/unwind_i.h

## Purpose
- This file exists to bridge target-specific public headers into libunwind internal declarations and target-local entry points.
- It primarily defines declarations, macros, or inline helpers that shape how neighboring translation units compile and interpret machine state.

## Important APIs/Data Structures
- Important data structures/types mentioned here: `unw_addr_space_t`, `unw_cursor_t`.
- Notable macros/constants: `unwind_i_h`, `loongarch64_lock`, `loongarch64_local_resume`, `loongarch64_local_addr_space_init`.
- Direct includes: `<stdint.h>`, `<libunwind-loongarch64.h>`, `"libunwind_i.h"`.

## Control Flow
- The file has no standalone runtime function bodies; its effect is mainly through declarations, macros, and compile-time layout constants.

## Dependencies
- Compile-time dependencies come from `<stdint.h>`, `<libunwind-loongarch64.h>`, `"libunwind_i.h"`.

## Integration Points
- It also participates in address-space integration, so accessor tables and caching policy directly affect the behavior seen here.

## Risks
- The code is thin and mostly delegates elsewhere, so its main risk is behavioral drift when paired helpers or accessors change without corresponding updates here.

## Test/Build Signals
- Build signal: inclusion from the target backend must succeed without conflicting declarations or stale layout macros.

