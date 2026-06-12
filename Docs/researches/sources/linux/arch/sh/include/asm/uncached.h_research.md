# Research: sources/linux/arch/sh/include/asm/uncached.h

## Purpose
Defines helpers for converting SH addresses into uncached aliases.

## Important APIs/Data Structures
- Primary callable routines include `virt_addr_uncached`, `uncached_init`, `uncached_resize`.
- Important macros and constants include `__ASM_SH_UNCACHED_H`, `jump_to_uncached()`, `back_to_cached()`, `virt_addr_uncached(kaddr)`, `uncached_init()`, `uncached_resize(size)`.
- Direct include dependencies visible in the file are `<linux/bug.h>`.

## Control Flow
- The file's executable flow is concentrated in `virt_addr_uncached`, `uncached_init`, `uncached_resize`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<linux/bug.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_UNCACHED_MAPPING`.
- Cross-file linkage is visible through extern declarations like `virt_addr_uncached`, `uncached_init`, `uncached_resize`, `cached_to_uncached`, `uncached_size`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Cache maintenance mistakes can leave stale instructions or dirty data visible to other mappings, which usually shows up as sporadic faults or silent corruption.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `virt_addr_uncached`, `uncached_init`, `uncached_resize`.
- File shape signal: this header is 59 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
