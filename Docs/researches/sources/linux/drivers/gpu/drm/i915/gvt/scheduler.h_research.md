# Research: sources/linux/drivers/gpu/drm/i915/gvt/scheduler.h

## Purpose
`scheduler.h` declares the GVT workload scheduler, shadow context bookkeeping, and public vGPU submission APIs. It is the contract between GVT lifecycle/submission code and the scheduler implementation in `scheduler.c`.

## Important APIs/Data Structures
- `struct intel_gvt_workload_scheduler` stores current/next vGPU scheduling state, current workload per engine, reschedule flag, MMIO context owner tracking, engine kthreads, wait queues, and scheduler-policy hooks.
- `struct shadow_indirect_ctx`, `struct shadow_per_ctx`, and `struct intel_shadow_wa_ctx` describe shadowed render workaround contexts.
- `struct intel_vgpu_workload` is the central workload descriptor, carrying vGPU, engine, `i915_request`, shadow MM, ring fields, guest context descriptor, pending events, shadow ring buffer pointer, shadow batch list, WA context, and OA register snapshots.
- `struct intel_vgpu_shadow_bb` tracks a shadow batch-buffer GEM object, VMA, CPU mapping, relocation command pointer, offset, and PPGTT/GGTT addressing mode.
- `workload_q_head(vgpu, e)` maps a vGPU and engine to the per-engine workload queue.

## Control Flow
This header does not execute control flow, but it encodes the scheduler lifecycle: initialize scheduler, set up vGPU submission, create and queue workloads, wait for idleness, reset/clean submission state, and finally clean the scheduler.

## Dependencies
- Includes `gt/intel_engine_types.h` for engine identifiers and masks.
- Includes GVT `execlist.h` for context descriptor format and ELSP dword structures.
- Includes GVT `interrupt.h` for `INTEL_GVT_EVENT_MAX` and pending event bitmaps.
- Refers to i915/GVT types such as `intel_gvt`, `intel_vgpu`, `intel_vgpu_mm`, `i915_request`, `intel_engine_cs`, `drm_i915_gem_object`, and `i915_vma`.

## Integration Points
- Used by GVT vGPU lifecycle code to set up, reset, and tear down submission resources.
- Used by execlist emulation to create and queue workloads from guest-submitted context descriptors.
- The public `intel_vgpu_execlist_submission_ops` symbol lets the scheduler select the execlist-backed virtual submission implementation.

## Risks
- Layout changes to `intel_vgpu_workload` affect kmem-cache usercopy bounds in `scheduler.c`.
- Ring/context fields are shared between guest state parsing, validation, submission, and completion; changing their types or semantics can break wrap/head/tail handling.
- `pending_events` size must remain aligned with `INTEL_GVT_EVENT_MAX`.
- The `workload_q_head()` macro assumes `engine->id` indexes `vgpu->submission.workload_q_head`.

## Test/Build Signals
- Header build correctness is visible through all GVT compilation units that include it.
- ABI-like internal signals include successful compilation of scheduler, execlist submission, interrupt, and vGPU lifecycle code.
- Runtime validation should show per-engine workload queues and current workload pointers staying consistent across create, queue, reset, and destroy paths.
