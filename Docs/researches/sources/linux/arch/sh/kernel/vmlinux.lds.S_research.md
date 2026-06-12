# Research: sources/linux/arch/sh/kernel/vmlinux.lds.S

## Purpose
- Defines the SH kernel link layout for `vmlinux`, including text/data placement, exception tables, init sections, and debug section retention.

## Important APIs/Data Structures
- Important linker constructs are `_start`, `SECTIONS`, and the standard kernel section macros pulled in from linker-script headers.
- Locally defined functions include AT.

## Control Flow
- The linker script establishes program order for executable, read-only, writable, BSS, init, and debug sections so the final image matches SH boot and runtime expectations.

## Dependencies
- Includes architecture and kernel interfaces: asm/thread_info.h, asm/cache.h, asm/vmlinux.lds.h.
- Depends on generic kernel linker-script macros plus SH-specific cache/page constants from included headers.

## Integration Points
- Consumed by the final kernel link step and implicitly coupled to boot code, exception tables, and memory-init code that assume specific section boundaries.

## Risks
- Section-order mistakes can break boot, discard required metadata, or misplace exception/debug tables.

## Test/Build Signals
- File size is 96 lines, which is a rough signal of maintenance complexity and review surface.
- Build signals are the `ENTRY(_start)` directive and section macros; validation is successful final link and boot of the produced `vmlinux`.
