# Research: sources/linux/arch/sparc/include/asm/setup.h

## Purpose
SPARC early-boot and machine-setup declarations, including device scanning and instruction-emulation helpers.

## Important APIs/Data Structures
- Exported or inline entry points: `sparc_floppy_request_irq`, `device_scan`, `safe_compute_effective_address`, `start_early_boot`, `handle_ldf_stq`, `handle_ld_nf`, `sunhv_migrate_hvcons_irq`, `sun_do_break`.
- Important data structures/types: `pt_regs`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<linux/interrupt.h>`, `<uapi/asm/setup.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space. Early-boot annotations suggest that init-path builds and boot-time smoke coverage matter more than unit-style tests.
