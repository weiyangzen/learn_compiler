# Research: sources/linux/arch/sh/include/asm/fixmap.h

## Purpose
Defines the SH fixed virtual address slots that early boot, I/O mapping, and kmap-style code use for stable temporary mappings.

## Important APIs/Data Structures
- Primary callable routines include `__clear_fixmap`, `__set_fixmap`.
- Key data structures or typed layouts include `enum fixed_addresses`.
- Important macros and constants include `_ASM_FIXMAP_H`, `FIX_N_COLOURS`, `FIX_N_IOREMAPS`, `FIXADDR_TOP`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXMAP_PAGE_NOCACHE`.
- Direct include dependencies visible in the file are `<linux/kernel.h>`, `<linux/threads.h>`, `<asm/page.h>`, `<asm-generic/fixmap.h>`.

## Control Flow
- The file's executable flow is concentrated in `__clear_fixmap`, `__set_fixmap`, which are the main entry points other SH code reaches.
- Runtime flow normally enters through generic MM helpers, which then use these macros and inline helpers while building, tearing down, or validating mappings.

## Dependencies
- Direct include dependencies are `<linux/kernel.h>`, `<linux/threads.h>`, `<asm/page.h>`, `<asm-generic/fixmap.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_IOREMAP_FIXED`.
- Cross-file linkage is visible through extern declarations like `__set_fixmap`, `__clear_fixmap`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Core memory-management code integrates these helpers during map, fault, TLB, and teardown operations.

## Risks
- Page-table definition bugs corrupt translation state and tend to fail late in boot, on mmap-heavy workloads, or during fault handling.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__clear_fixmap`, `__set_fixmap`.
- Boot, mmap activity, fork/exec, and page-fault-heavy workloads are the best signals that the mapping definitions remain coherent.
- File shape signal: this header is 86 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
