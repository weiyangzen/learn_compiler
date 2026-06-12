# Research: sources/linux/arch/x86/include/asm/kdebug.h

## Purpose
Declares x86 die/oops reporting interfaces and enums used by trap, BUG, and diagnostic paths.

## Important APIs/Data Structures
- Exported or inline routines: `die`, `die_addr`, `__die`, `show_stack_regs`, `show_iret_regs`, `oops_begin`, `oops_end`
- Key data structures: structs `pt_regs`; enums `die_val`, `show_regs_mode`.
- Important macros/constants: `_ASM_X86_KDEBUG_H`

## Control Flow
Exception paths call `die()` / `__die()`, begin and end oops processing around reporting, and use the register-dump helpers declared here.

## Dependencies
- Direct includes: `<linux/notifier.h>`.
- Build signal from the file itself: approximately 45 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by low-level exception handling, oops generation, register dumping, and notifier-based debug machinery.

## Risks
Debug paths matter most during failure, so interface drift can hide the root cause of serious faults.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
