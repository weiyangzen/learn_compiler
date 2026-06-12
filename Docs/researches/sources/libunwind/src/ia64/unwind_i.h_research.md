# Research: sources/libunwind/src/ia64/unwind_i.h

## Purpose
- This file exists to bridge target-specific public headers into libunwind internal declarations and target-local entry points.
- It primarily defines declarations, macros, or inline helpers that shape how neighboring translation units compile and interpret machine state.

## Important APIs/Data Structures
- Function surface: `inlined_uc_addr`, `uc_addr`, `ia64_read_only_reg`, `ia64_getfp`, `ia64_putfp`, `ia64_get`, `ia64_put`, `ia64_getfp`.
- Important data structures/types mentioned here: `struct cursor`, `struct ia64_unwind_block`, `struct ia64_reg_info`, `struct ia64_labeled_state`, `struct ia64_reg_state`, `struct ia64_state_record`, `struct rbs_area`, `unw_word_t`.
- Notable macros/constants: `unwind_i_h`, `IA64_UNW_VER`, `IA64_UNW_FLAG_MASK`, `IA64_UNW_FLAG_OSMASK`, `IA64_UNW_FLAG_EHANDLER`, `IA64_UNW_FLAG_UHANDLER`.
- Direct includes: `<string.h>`, `<inttypes.h>`, `<libunwind-ia64.h>`, `"rse.h"`, `"libunwind_i.h"`.

## Control Flow
- `inlined_uc_addr` coordinates `target_is_big_endian` and uses if x1, switch x1.
- `uc_addr` coordinates `__builtin_constant_p`, `inlined_uc_addr`, `tdep_uc_addr` and uses if x1.
- `ia64_read_only_reg` is mostly self-contained.
- `ia64_getfp` coordinates `Debug` and uses if x1.
- In-file maintenance notes: `XXX should be in glibc:`.

## Dependencies
- Compile-time dependencies come from `<string.h>`, `<inttypes.h>`, `<libunwind-ia64.h>`, `"rse.h"`, `"libunwind_i.h"`.
- Runtime helper dependencies visible in this file include `target_is_big_endian`, `__builtin_constant_p`, `inlined_uc_addr`, `tdep_uc_addr`, `Debug`, `ia64_read_only_reg`, `ia64_uc_access_fpreg`, `ia64_getfp`, `ia64_uc_access_reg`, `memset`.

## Integration Points
- Public or externally reachable entry points in this file: `inlined_uc_addr`, `uc_addr`, `ia64_read_only_reg`, `ia64_getfp`, `ia64_putfp`, `ia64_get`.
- It also participates in address-space integration, so accessor tables and caching policy directly affect the behavior seen here.

## Risks
- The source carries an explicit maintenance warning: `XXX should be in glibc:`.
- Correctness depends on hard-coded ABI and OS layout assumptions; kernel or libc layout drift would break unwinding or context restore.
- The implementation performs raw memory access or mapping, so bad addresses or stale remote state can surface as low-level faults or partial unwinds.

## Test/Build Signals
- Build signal: inclusion from the target backend must succeed without conflicting declarations or stale layout macros.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.
- Runtime signal: debug logging hooks are present, which helps validate control flow in instrumented builds.

