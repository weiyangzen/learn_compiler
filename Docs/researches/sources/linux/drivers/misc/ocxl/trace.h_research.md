# Research: sources/linux/drivers/misc/ocxl/trace.h

## Purpose
Declares the tracepoint event schema for OCXL MMU notifier activity, context lifecycle, PASID termination, translation faults, and AFU IRQ allocation/free/receive.

## Important APIs/Data Structures
Trace events include `ocxl_mmu_notifier_range`, `ocxl_init_mmu_notifier`, `ocxl_release_mmu_notifier`, `ocxl_context_add`, `ocxl_context_remove`, `ocxl_terminate_pasid`, `ocxl_fault`, `ocxl_fault_ack`, `ocxl_afu_irq_alloc`, `ocxl_afu_irq_free`, and `ocxl_afu_irq_receive`. It uses event classes for repeated context and fault layouts.

## Control Flow
This header is included by trace call sites for declarations and by `trace.c` for instantiation. Each event defines argument lists, recorded fields, assignment logic, and formatted output.

## Dependencies
Depends on Linux tracepoint macros and requires `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` to point back to this local header for `define_trace.h`.

## Integration Points
`link.c` uses context, notifier, fault, and fault-ack events. Other OCXL files outside this list can use PASID termination and AFU IRQ events.

## Risks
Tracepoint field changes affect userspace tracing scripts and debugging workflows. Pointer fields such as SPA addresses are diagnostic only and should not be treated as stable ABI.

## Test/Build Signals
Build validates trace macro expansion. Runtime tests can enable OCXL trace events and observe records during AFU context attach, fault handling, and IRQ allocation.
