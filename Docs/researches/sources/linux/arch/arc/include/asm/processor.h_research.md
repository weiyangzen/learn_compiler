# Research: sources/linux/arch/arc/include/asm/processor.h

## Purpose
Defines per-task ARC thread state, task register accessors, and the architecture virtual-address layout constants exposed to core process code.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The header is declarative: `thread_struct` expands when DSP/FPU save-restore is enabled, task register macros reconstruct saved state from the kernel stack, and memory-map constants shape user/kernel VM placement.

## Dependencies
- Includes: <asm/ptrace.h>, <asm/dsp.h>, <asm/fpu.h>

## Integration Points
Used by scheduler, fork/exec, stack walkers, and VM code. `task_pt_regs()`, `TSK_K_*`, and `TASK_SIZE` are particularly central to process and signal handling.

## Risks
The stack layout macros must stay synchronized with `process.c`, `ctx_sw_asm.S`, and entry code. Any mismatch breaks unwinding, ptrace, or return-to-user paths.

## Test/Build Signals
Covered indirectly by task switching, fork/exec, ptrace, and stack-trace code; compile failures appear quickly if the layout drifts.
