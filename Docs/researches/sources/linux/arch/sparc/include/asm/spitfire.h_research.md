# Research: sources/linux/arch/sparc/include/asm/spitfire.h

## Purpose
Extensive SPARC64 Spitfire/Cheetah register, TLB, and cache helper definitions used by low-level MMU code.

## Important APIs/Data Structures
- Key macros/constants: `TSB_TAG_TARGET`, `TLB_SFSR`, `TSB_REG`, `TLB_TAG_ACCESS`, `VIRT_WATCHPOINT`, `PHYS_WATCHPOINT`, `TSB_EXTENSION_P`, `TSB_EXTENSION_S`, and 32 more.
- Exported or inline entry points: `cheetah_enable_pcache`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<asm/asi.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
