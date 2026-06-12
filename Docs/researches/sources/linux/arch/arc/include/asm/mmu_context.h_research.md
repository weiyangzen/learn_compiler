# Research: sources/linux/arch/arc/include/asm/mmu_context.h

## Purpose
Manages ARC MMU context identifiers (ASIDs) across CPUs and context switches.

## Important APIs/Data Structures
- Inline or declared helpers such as `get_new_mmu_context` and `destroy_context`: entry points consumed by ARC low-level code.
- Macros/constants such as `MM_CTXT_ASID_MASK`, `MM_CTXT_CYCLE_MASK`, `MM_CTXT_FIRST_CYCLE`, `MM_CTXT_NO_ASID`, `asid_mm`, and `hw_pid`: compile-time contract exported by this header.
- Included headers `linux/sched/mm.h`, `asm/tlb.h`, `asm-generic/mm_hooks.h`, and `asm-generic/mmu_context.h`: upstream contracts this header extends or wraps.

## Control Flow
`get_new_mmu_context()` decides whether an MM already matches the current ASID cycle, increments the per-CPU ASID cache when a new context is required, handles rollover when the low ASID bits wrap, and publishes the new context back into the MM structure. The rest of the file provides init/destroy helpers expected by the generic MM layer.

## Dependencies
- Header dependencies: `linux/sched/mm.h`, `asm/tlb.h`, `asm-generic/mm_hooks.h`, and `asm-generic/mmu_context.h`.
- Configuration coupling: `CONFIG_DEBUG_PREEMPT`.

## Integration Points
This header is pulled into ARC context-switch and TLB paths and ties per-CPU ASID storage to generic Linux MM hooks.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_DEBUG_PREEMPT`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
