# Research: sources/linux/arch/sparc/include/asm/string.h

## Purpose
SPARC string and memory operation declarations plus arch-provided builtin mappings.

## Important APIs/Data Structures
- Key macros/constants: `__HAVE_ARCH_MEMMOVE`, `__HAVE_ARCH_MEMCPY`, `memcpy`, `__HAVE_ARCH_MEMSET`, `memset`, `__HAVE_ARCH_MEMSCAN`, `memscan`, `__HAVE_ARCH_MEMCMP`, and 2 more.
- Exported or inline entry points: `memmove`, `__memscan_zero`, `__memscan_generic`, `memcmp`, `strlen`, `strncmp`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<asm/string_64.h>`, `<asm/string_32.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
