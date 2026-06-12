# Research: sources/linux/arch/mips/lib/Makefile

## Purpose
- Selects which MIPS architecture-specific library routines and debugging helpers are built into the kernel image.

## Important APIs/Data Structures
- `lib-y` holds always-linked low-level primitives such as bitops, checksumming, memcpy/memset, user-string helpers, atomics, and uncached execution support.
- Conditional `obj-*` entries add PCI I/O helpers, TLB dump support, and libgcc-style byte-swap/multiply helpers.

## Control Flow
- Kbuild always includes the core assembly/C helper objects, then conditionally replaces `csum_partial.o` when `CONFIG_GENERIC_CSUM` is set and adds debug/PCl support objects based on config.
- Separate `obj-y` lines pull in libgcc-compatibility routines that the compiler may emit.

## Dependencies
- Depends on architecture config such as `CONFIG_PCI`, `CONFIG_GENERIC_CSUM`, `CONFIG_CPU_GENERIC_DUMP_TLB`, and `CONFIG_CPU_R3000`.

## Integration Points
- This file decides which low-level primitives back generic kernel functionality on MIPS, including copy routines, delay loops, checksum code, and debug helpers.

## Risks
- A build-selection mistake here changes core ABI-level helpers that many unrelated subsystems rely on, so failures appear system-wide rather than locally.

## Test/Build Signals
- Produced object lists are the build signal.
- Runtime validation comes from correct behavior of memory/string/user-copy/checksum primitives and optional TLB dump helpers.
