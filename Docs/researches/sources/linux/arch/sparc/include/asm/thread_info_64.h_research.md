# Research: sources/linux/arch/sparc/include/asm/thread_info_64.h

## Purpose
SPARC64 `thread_info` layout, register-window buffers, trap flags, and low-level task metadata.

## Important APIs/Data Structures
- Key macros/constants: `NSWINS`, `TI_FLAG_BYTE_FAULT_CODE`, `TI_FLAG_FAULT_CODE_SHIFT`, `TI_FLAG_BYTE_WSTATE`, `TI_FLAG_WSTATE_SHIFT`, `TI_FLAG_BYTE_NOERROR`, `TI_FLAG_BYTE_NOERROR_SHIFT`, `TI_FLAG_BYTE_FPDEPTH`, and 89 more.
- Exported or inline entry points: `__attribute__`, `asm`, `current_thread_info`.
- Important data structures/types: `task_struct`, `thread_info`, `pt_regs`, `reg_window`, `for`, `from`.

## Control Flow
The control path is implicit: low-level trap, syscall, and scheduler code assumes this exact layout when reading the current CPU’s thread pointer, stacking register windows, or checking per-thread flags. Any change here alters multiple assembly and C fast paths at once.

## Dependencies
- Direct includes: `<asm/page.h>`, `<asm/ptrace.h>`, `<asm/types.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
