# Research: sources/linux/arch/nios2/kernel/nios2_ksyms.c

## Purpose
This translation unit implements exported Nios II architecture symbols for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Exports architecture symbols including `memcpy`, `memset`, `memmove`, `flush_icache_range`, `name`.
- Important macros and constants include `DECLARE_EXPORT`.
- The file is built around dependencies from `<linux/export.h>`, `<linux/string.h>`, `<linux/pgtable.h>`, `<asm/cacheflush.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/export.h>`, `<linux/string.h>`, `<linux/pgtable.h>`, `<asm/cacheflush.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because the file exports symbols to the rest of the architecture port, a local contract change can break distant callers without an obvious compile-time warning.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `DECLARE_EXPORT` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
