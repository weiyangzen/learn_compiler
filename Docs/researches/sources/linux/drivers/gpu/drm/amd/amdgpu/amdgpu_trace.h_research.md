# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_trace.h

## Purpose
This header defines AMDGPU tracepoints for register access, interrupts, buffer objects, command submission, scheduler execution, VM mapping and PTE updates, PASID allocation, isolation, cleaner shaders, BO lists/status/moves, IB pipe sync, and reset register dumps.

## Important APIs/Data Structures
Trace events include `amdgpu_device_rreg`, `amdgpu_device_wreg`, `amdgpu_iv`, `amdgpu_bo_create`, `amdgpu_cs`, `amdgpu_cs_ioctl`, `amdgpu_sched_run_job`, `amdgpu_vm_grab_id`, `amdgpu_vm_bo_map`, `amdgpu_vm_bo_unmap`, `amdgpu_vm_bo_update`, `amdgpu_vm_bo_mapping`, `amdgpu_vm_bo_cs`, `amdgpu_vm_update_ptes`, `amdgpu_vm_set_ptes`, `amdgpu_vm_copy_ptes`, `amdgpu_vm_flush`, `amdgpu_pasid_allocated`, `amdgpu_pasid_freed`, `amdgpu_isolation`, `amdgpu_cleaner_shader`, `amdgpu_bo_list_set`, `amdgpu_cs_bo_status`, `amdgpu_bo_move`, `amdgpu_ib_pipe_sync`, and `amdgpu_reset_reg_dumps`.

## Control Flow
Each tracepoint declares a prototype, argument mapping, stored entry fields, fast assignment block, and formatted print string. Shared event classes are used for VM mappings and PASID events. The file ends by setting `TRACE_INCLUDE_PATH` and including `<trace/define_trace.h>` outside the include guard as required by Linux tracepoint generation.

## Dependencies
It depends on Linux tracepoint infrastructure, AMDGPU job/ring/BO/VM structures, DMA fences, VM mapping helpers, and stringification/types headers. `AMDGPU_JOB_GET_TIMELINE_NAME` accesses scheduler fence operations to name job timelines.

## Integration Points
Register access helpers call device rreg/wreg tracepoints. CS, VM, scheduler, BO, PASID, reset, and fence synchronization paths can emit the other events to ftrace/perf tooling. `amdgpu_trace_points.c` instantiates the tracepoints by defining `CREATE_TRACE_POINTS`.

## Risks
Tracepoint field expressions dereference rich AMDGPU structures and must match current structure layouts. Dynamic arrays in `amdgpu_vm_update_ptes` can be large based on `nptes`. Format strings and field types must remain consistent to avoid trace decode errors. Because the include path is explicit and relative, file movement requires updating trace include metadata.

## Test/Build Signals
Build signals include successful tracepoint code generation and no duplicate trace definitions except through the intended `CREATE_TRACE_POINTS` unit. Runtime signals include visible events under `/sys/kernel/tracing/events/amdgpu/` and correct trace output during register access, CS submission, VM updates, and reset diagnostics.
