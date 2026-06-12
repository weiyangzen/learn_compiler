# Research: sources/linux/arch/x86/include/asm/trace/irq_vectors.h

## Purpose
Provides tracepoint definitions for x86 interrupt-vector entry/exit and vector-management state changes, especially around local APIC delivery, IRQ reservation, allocation, activation, and teardown.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(x86_irq_vector)` defines the base event shape for simple vector entry/exit probes, and `DEFINE_IRQ_VECTOR_EVENT(name)` expands it into paired `*_entry` and `*_exit` events for handlers such as `local_timer`, `spurious_apic`, `error_apic`, `x86_platform_ipi`, `reschedule`, and others. Additional `TRACE_EVENT` or event classes cover `vector_config`, `vector_update`, `vector_clear`, `vector_reserve*`, `vector_alloc*`, `vector_activate*`, `vector_teardown`, `vector_setup`, and `vector_free_moved`.

## Control Flow
The intended control flow is: APIC/vector code emits entry/exit events when dispatching special vectors, then emits management events as IRQs are configured, reserved, allocated, activated, moved, or freed. The `TP_fast_assign` blocks normalize some return conventions, for example storing `vector=0` on allocation failure and sanitizing positive return values to zero in the trace payload.

## Dependencies
It depends on `linux/tracepoint.h` and only becomes active under `CONFIG_X86_LOCAL_APIC`; subsets are further gated by `CONFIG_IRQ_WORK`, `CONFIG_SMP`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_X86_MCE_AMD`, and `CONFIG_X86_THERMAL_VECTOR`. The `TRACE_EVENT_PERF_PERM` hook adds a perf-specific permission rule for `irq_work_exit`.

## Integration Points
The header plugs into x86 APIC/vector management code and into perf/ftrace consumers that need to study interrupt latency or vector churn. The perf permission guard is an explicit integration point preventing `irq_work_exit` sampling from recursively generating more `irq_work`.

## Risks
This file is macro-heavy and config-fragmented, so adding or renaming vectors can easily create mismatches between emitted events and available handlers. The special-case perf denial for `irq_work_exit` highlights a genuine recursion hazard if tracing semantics are changed without considering interrupt-side effects.

## Test/Build Signals
Build-time coverage comes from the various config guards and successful tracepoint generation. Runtime signals include presence of the corresponding `irq_vectors:*` events, correct paired entry/exit behavior under APIC activity, and absence of perf recursion when `irq_work_exit` is sampled.
