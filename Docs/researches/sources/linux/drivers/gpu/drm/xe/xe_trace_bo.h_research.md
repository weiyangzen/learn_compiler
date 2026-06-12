# Research: sources/linux/drivers/gpu/drm/xe/xe_trace_bo.h

## Purpose
Declares Xe tracepoints for buffer object, virtual memory area, and virtual memory lifecycle and invalidation activity.

## Important APIs/Data Structures
- `xe_bo` event class records device, size, flags, and owning VM.
- `xe_bo_move` records object migration between memory placements using `xe_mem_type_to_name`.
- `xe_vma` event class records VMA pointer, VM, ASID, start/end GPU virtual address, and userptr address.
- `xe_vm` event class records VM pointer, ASID, and flags.

## Control Flow
The trace classes collect common payloads in `TP_fast_assign()` and concrete `DEFINE_EVENT` declarations name specific call-site meanings such as create, validate, bind, unbind, pagefault, invalidate, evict, rebind, VM create/free/restart, and VM operation failure.

## Dependencies
Uses Linux tracepoints, `xe_bo.h`, `xe_bo_types.h`, and `xe_vm.h`. The VMA trace events depend on helpers such as `xe_vma_vm()`, `xe_vma_start()`, `xe_vma_end()`, and `xe_vma_userptr()`.

## Integration Points
Callers in BO, VM, VMA, page-fault, and userptr paths use the generated `trace_xe_*()` functions. The header is instantiated by `xe_trace_bo.c` and exports formatted records for ftrace/perf analysis.

## Risks
Tracepoint execution assumes the supplied BO/VMA/VM objects are valid at the time of tracing. Address and ASID fields can expose sensitive memory-layout information through tracing. Event-layout changes may affect external debug scripts.

## Test/Build Signals
Build signal is successful trace generation from `xe_trace_bo.c`. Runtime signal is visible `xe_bo_*`, `xe_vma_*`, and `xe_vm_*` events during object creation, migration, binding, invalidation, and VM teardown.
