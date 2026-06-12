# Research: sources/linux/arch/riscv/kernel/kernel_mode_vector.c

## Purpose
Manages safe kernel use of RISC-V vector registers, including optional preemptive nesting support that tracks kernel and user vector ownership precisely.

## Important APIs/Data Structures
- Basic ownership API: `get_cpu_vector_context()` and `put_cpu_vector_context()`.
- Kernel-facing API: `kernel_vector_begin()` and `kernel_vector_end()`.
- Preemptive support helpers under `CONFIG_RISCV_ISA_V_PREEMPTIVE`: `riscv_v_start_kernel_context()`, `riscv_v_stop_kernel_context()`, `riscv_v_context_nesting_start()`, `riscv_v_context_nesting_end()`.
- Per-task state is tracked through `current->thread.riscv_v_flags`, `thread.vstate`, and `thread.kernel_vstate`.

## Control Flow
The simple path disables softirqs or preemption, marks kernel vector ownership, and later releases it. The richer preemptive path distinguishes whether vector state is already active, whether nesting depth is nonzero, and whether hardware vector state belongs to user or kernel memory-backed state. `kernel_vector_begin()` either saves user vector state and claims hardware ownership or nests within an existing kernel context, then enables vector execution. `kernel_vector_end()` disables vector execution and either restores previous kernel-preemptive state or releases CPU ownership entirely. Trap-entry/exit assembly in `entry.S` calls the nesting hooks with IRQs disabled so nested kernel use can mark dirty state and restore saved kernel context only when the nesting depth returns to zero.

## Dependencies
Depends on vector hardware helpers, task-switch state definitions, SIMD policy helpers such as `may_use_simd()`, and the trap-entry hooks in `entry.S`.

## Integration Points
Coordinates directly with the exception path, task vector-state save/restore, and cpufeature-controlled vector availability. It is the main safe interface for in-kernel vector consumers.

## Risks
- Ownership transitions are subtle; errors can leak user vector state into kernel use or vice versa.
- Nested/preemptive behavior is configuration-specific and sensitive to IRQ/preemption context.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(kernel_vector_begin/end)` marks the supported external API.
- Major build switch is `CONFIG_RISCV_ISA_V_PREEMPTIVE`.
