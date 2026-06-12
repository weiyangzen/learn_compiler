# Research: sources/linux/arch/s390/include/asm/percpu.h

## Purpose
Implements s390-specific per-CPU addressing and atomic per-CPU operations, leveraging lowcore-stored offsets and, on newer machine generations, dedicated atomic instructions.

## Important APIs/data structures
Key items are `__my_cpu_offset`, `arch_raw_cpu_ptr()`, the fallback macro `arch_this_cpu_to_op_simple`, newer-machine helpers like `arch_this_cpu_add()` and `arch_this_cpu_to_op()`, and operations such as `this_cpu_add_*`, `this_cpu_cmpxchg_*`, `this_cpu_cmpxchg128()`, and `this_cpu_xchg_*`.

## Control flow
Pointer derivation reads the current CPU’s percpu offset from lowcore, with an alternatives-based adjustment for relocated lowcore. Update operations disable preemption, compute the CPU-local pointer, perform either cmpxchg loops or dedicated atomic instructions depending on `MARCH_HAS_Z196_FEATURES`, then re-enable preemption.

## Dependencies
Depends on preemption control, cmpxchg helpers, machine-generation macros from `asm/march.h`, and lowcore layout from `asm/lowcore.h`.

## Integration points
Used by generic per-CPU APIs throughout the kernel on s390. The file is also tightly coupled to lowcore relocation and machine-generation feature policy.

## Risks
This is core concurrency infrastructure. Preemption handling, atomic instruction availability, and lowcore offset calculation all have to be correct. The split between old-machine cmpxchg loops and newer instruction sequences increases the matrix of possible bugs.

## Test/build signals
Signals come from broad SMP stability, percpu counter correctness, and boot/runtime behavior across both pre-Z196 and Z196+ configurations if those remain supported.
