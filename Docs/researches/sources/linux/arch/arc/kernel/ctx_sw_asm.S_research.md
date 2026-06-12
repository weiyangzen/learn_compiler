# Research: sources/linux/arch/arc/kernel/ctx_sw_asm.S

## Purpose
Implements the low-level ARC context switch routine `__switch_to` in hand-written assembly.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The routine saves the outgoing task's frame and callee-saved registers, records the resulting kernel stack pointer in `thread_info`, switches `_current_task`, loads the next task's saved stack pointer, and restores its kernel context before returning.

## Dependencies
- Includes: <linux/linkage.h>, <asm/entry.h>       /* For the SAVE_* macros */, <asm/asm-offsets.h>

## Integration Points
Called by the scheduler through `switch_to()` after optional DSP/FPU save-restore in `asm/switch_to.h`.

## Risks
This code depends on exact stack layout and `asm-offsets.h` values. Any divergence from `thread_info`, `thread_struct`, or process stack conventions corrupts scheduling.

## Test/Build Signals
Covered by every context switch and by fork/exec paths that later unwind through the saved kernel frame.
