# Research: sources/linux/arch/mips/kernel/r2300_switch.S

## Purpose
This assembly file implements the low-level task switch routine `resume` for R2300-class MIPS CPUs.

## Important APIs/data structures
- `resume(task_struct *prev, task_struct *next, struct thread_info *next_ti)`: sole exported control path.
- It saves and restores `THREAD_STATUS`, preserved registers, return address, and the kernel stack pointer.
- It optionally updates `__stack_chk_guard` from `TASK_STACK_CANARY` when stack protector is enabled on non-SMP builds.

## Control flow
`resume` saves the outgoing task’s CP0 status and non-scratch registers, stores `ra`, optionally refreshes the stack canary, switches `$28` to the incoming `thread_info`, restores the incoming preserved registers, updates `kernelsp`, merges selected interrupt/status bits from the current CPU state with the incoming saved thread status, writes CP0 status, returns the previous task in `v0`, and jumps to the restored `ra`.

## Dependencies
The file depends on the thread-structure offsets and assembly save/restore macros supplied by the MIPS architecture headers. It is specific to the older R2300 switch model and uses classic 32-bit stores.

## Integration points
This is the architecture leaf that the scheduler ultimately relies on when switching tasks on affected CPUs. It pairs with the higher-level thread setup in `process.c`.

## Risks
Task-switch assembly is inherently high-risk: any offset drift against `thread_struct`, incorrect status-bit masking, or stack-pointer ordering bug can crash immediately or corrupt task state subtly.

## Test/build signals
The main signals are successful assembly and correct scheduler behavior on R2300-class systems: stable context switching, working preserved registers, and no kernel stack corruption when stack protector is enabled.
