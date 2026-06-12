# Research: sources/linux/arch/powerpc/include/asm/membarrier.h

## Purpose
Implements the PowerPC architecture hook required by the Linux membarrier subsystem during MM switches. It decides when a full barrier is needed before returning to userspace after task switching.

## Important APIs/Data Structures
The only API is `membarrier_arch_switch_mm(struct mm_struct *prev, struct mm_struct *next, struct task_struct *tsk)`. It examines `next->membarrier_state` and issues `smp_mb()` only when the expedited membarrier bits are present and a previous mm exists.

## Control Flow
Runtime control flow is a fast-path return for the common case where no expedited membarrier state is active or there is no previous mm. Otherwise it executes a full memory barrier to satisfy the membarrier system-call contract.

## Dependencies
Dependencies are the generic membarrier state bits, atomic read helpers, SMP configuration, and scheduler MM-switch machinery that invokes this hook.

## Integration Points
This header integrates directly with context-switch code and the generic membarrier subsystem, providing the architecture-specific barrier placement required by PowerPC memory-ordering rules.

## Risks
Risk lies in the barrier condition. Relaxing it too far violates the membarrier contract, while over-serializing every switch would add avoidable overhead. The comments document the exact reasoning, so changes should preserve that protocol.

## Test/Build Signals
Build signals are straightforward for SMP and non-SMP builds. Runtime validation should include membarrier selftests that exercise expedited private/global barriers across MM switches.
