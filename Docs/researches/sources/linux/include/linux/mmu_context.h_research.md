# Research: sources/linux/include/linux/mmu_context.h

## Purpose
This header provides generic wrappers and defaults around architecture MMU context handling. It includes architecture definitions and supplies fallback behavior for IRQ-aware context switches, leaving an mm, CPU eligibility masks, address untagging, and page-table DMA compatibility.

## Important APIs/data structures
- `switch_mm_irqs_off` defaults to `switch_mm` unless an architecture overrides it.
- `leave_mm()` defaults to an empty inline function if not supplied by architecture code.
- `task_cpu_possible_mask()`, `task_cpu_possible()`, and `task_cpu_fallback_mask()` default to homogeneous CPU assumptions unless overridden.
- `mm_untag_mask()` defaults to all bits set, meaning no address tag stripping is required by default.
- `arch_pgtable_dma_compat()` defaults to true, meaning page tables are DMA-compatible unless architecture code says otherwise.

## Control flow
Scheduler and architecture context-switch paths call architecture-provided MMU context operations. If an architecture does not define specialized behavior, these defaults keep generic code compiling and assume no special CPU mask, tag, or DMA constraints.

## Dependencies
The header includes `asm/mmu_context.h` and `asm/mmu.h`, so architecture code can define the primary MMU context API before generic fallbacks are considered.

## Integration points
It integrates scheduler context switching, CPU affinity/heterogeneous CPU constraints, memory-tagging address handling, and DMA compatibility checks for page-table memory. Generic callers can use these names without per-architecture ifdefs.

## Risks
Fallbacks are only correct for architectures with homogeneous CPUs, no special leave-mm requirements, no address tags needing masking, and DMA-compatible page tables. Architectures with stricter requirements must override the macros or risk incorrect scheduling, context switching, address interpretation, or device interaction.

## Test/build signals
Build across architectures with custom and default MMU context behavior. Runtime signals include task migration across allowed CPUs, context-switch correctness, TLB/MMU state after leaving an mm, tagged-address handling where relevant, and DMA users that interact with page tables.
