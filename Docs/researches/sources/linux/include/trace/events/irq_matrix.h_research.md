# Research: sources/linux/include/trace/events/irq_matrix.h

## Purpose
`irq_matrix.h` defines tracepoints for IRQ matrix allocator global and per-CPU vector accounting.

## Important APIs/data structures
- `TRACE_SYSTEM` is `irq_matrix`.
- Trace events: `irq_matrix_online`, `irq_matrix_offline`, `irq_matrix_reserve`, `irq_matrix_remove_reserved`, `irq_matrix_assign_system`, `irq_matrix_reserve_managed`, `irq_matrix_remove_managed`, `irq_matrix_alloc_managed`, `irq_matrix_assign`, `irq_matrix_alloc`, `irq_matrix_free`
- Event classes/templates: `irq_matrix_global`, `irq_matrix_global_update`, `irq_matrix_cpu`
- Event classes record online maps, global available/reserved/allocated counts, CPU, available/managed/allocated vectors, and assigned bit.

## Control flow
The IRQ matrix allocator emits events when CPUs go online/offline, vectors are reserved/removed, system vectors assigned, and managed/unmanaged vectors allocated or freed.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads come from IRQ matrix allocator state.

## Integration points
Helps diagnose x86/APIC-style interrupt vector exhaustion and managed interrupt placement.

## Risks
Counters are snapshots of allocator state and require event ordering to explain leaks or fragmentation.

## Test/build signals
Build signal is IRQ matrix tracepoint compatibility; runtime signal is `events/irq_matrix/*` during CPU hotplug or IRQ allocation.
