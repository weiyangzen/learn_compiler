# Research: sources/linux/arch/riscv/kernel/kernel_mode_fpu.c

## Purpose
Provides a minimal API for temporarily borrowing the FPU in kernel context.

## Important APIs/Data Structures
- `kernel_fpu_begin()`.
- `kernel_fpu_end()`.
- Uses `fstate_save()`, `fstate_restore()`, `CSR_SSTATUS`, and `SR_FS`.

## Control Flow
`kernel_fpu_begin()` disables preemption, saves the current task’s FP state from hardware into memory, and marks FS enabled in status. `kernel_fpu_end()` clears FS, restores the saved task FP state back to hardware, and re-enables preemption.

## Dependencies
Depends on the higher-level FPU save/restore helpers backed by `fpu.S`, CSR accessors, and current-task register lookup.

## Integration Points
Serves kernel subsystems that need temporary scalar FP usage while preserving per-task FPU ownership.

## Risks
- Callers must bracket usage correctly; nesting or forgetting the end call can corrupt task FP state or leave preemption disabled.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL` on both functions indicates intended use outside the core architecture file.
