# Research: sources/linux/arch/sparc/include/asm/switch_to_32.h

## Purpose
SPARC32 context-switch helpers covering register-window/FPU handling and the scheduler-facing switch macro.

## Important APIs/Data Structures
- Key macros/constants: `SWITCH_ENTER`, `SWITCH_DO_LAZY_FPU`, `SWITCH_ENTER`, `SWITCH_DO_LAZY_FPU`, `prepare_arch_switch`, `switch_to`.
- Exported or inline entry points: `put_psr`, `clear_tsk_thread_flag`, `SWITCH_ENTER`, `SWITCH_DO_LAZY_FPU`, `cpumask_set_cpu`, `synchronize_user_stack`.
- Important data structures/types: `thread_info`.

## Control Flow
Scheduler code hits the `prepare_arch_switch` and `switch_to` surfaces defined here. The flow saves the outgoing task state that cannot remain live in registers, resolves SPARC-specific window/FPU corner cases, updates current-thread bookkeeping, and resumes the incoming task.

## Dependencies
- Direct includes: `<asm/smp.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
