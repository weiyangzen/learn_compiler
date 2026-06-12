# Research: sources/linux/arch/sparc/include/asm/thread_info_32.h

## Purpose
SPARC32 `thread_info` layout, stack sizing, and current-thread register binding.

## Important APIs/Data Structures
- Key macros/constants: `NSWINS`, `INIT_THREAD_INFO`, `current_thread_info`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `TI_UWINMASK`, `TI_TASK`, `TI_FLAGS`, and 29 more.
- Exported or inline entry points: `__attribute__`, `asm`.
- Important data structures/types: `thread_info`, `task_struct`, `reg_window32`, `from`.

## Control Flow
The control path is implicit: low-level trap, syscall, and scheduler code assumes this exact layout when reading the current CPU’s thread pointer, stacking register windows, or checking per-thread flags. Any change here alters multiple assembly and C fast paths at once.

## Dependencies
- Direct includes: `<asm/ptrace.h>`, `<asm/page.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
