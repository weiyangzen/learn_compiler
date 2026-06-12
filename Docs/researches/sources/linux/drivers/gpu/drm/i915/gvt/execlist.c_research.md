# Research: sources/linux/drivers/gpu/drm/i915/gvt/execlist.c

## Purpose
`execlist.c` emulates Intel logical-ring execlist submission state for a vGPU. It converts guest ELSP descriptor writes into GVT workloads, maintains virtual execlist slots, updates guest-visible execlist status and context status buffers, and raises virtual context-switch events.

## Important APIs and Data Structures
The main exported API is `intel_vgpu_submit_execlist()`. The file also defines `intel_vgpu_execlist_submission_ops`, whose init, reset, and clean callbacks wire execlist submission into the generic vGPU submission framework. It operates on `struct intel_vgpu_execlist`, `struct intel_vgpu_execlist_slot`, `struct execlist_ctx_descriptor_format`, `struct execlist_status_format`, and `struct execlist_context_status_format`.

## Control Flow
`intel_vgpu_submit_execlist()` reads two descriptors from `execlist->elsp_dwords`, validates that descriptor zero is valid and that submitted descriptors use privileged PPGTT access, then creates one workload per valid descriptor. The first workload captures the ELSP bundle and emulates schedule-in during preparation. Completion compares the completed descriptor with the next queued workload to detect lite-restore cases; otherwise it emulates schedule-out.

Schedule-in selects a virtual slot, copies descriptor pairs into it, updates running or pending slot state, emits idle-to-active, preempted, or lite-restore CSB entries as needed, and refreshes the virtual execlist status register. Schedule-out advances from context zero to context one, or moves pending to running, then emits context-complete and active-to-idle or idle-to-active CSB updates.

## Dependencies
The implementation depends on `gvt.h` for vGPU state, virtual MMIO access, workload queue helpers, interrupt injection, and GPA writes. It also depends on engine metadata from `struct intel_engine_cs`, engine IDs, hardware status page offsets, and `intel_vgpu_gma_to_gpa()` from GTT code to mirror CSB updates into guest memory.

## Integration Points
The scheduler/submission layer calls the ops object for execlist init, reset, and cleanup. Workload creation and queuing integrate through `intel_vgpu_create_workload()` and `intel_vgpu_queue_workload()`. Virtual interrupts are raised through `intel_vgpu_trigger_virtual_event()` using per-engine context-switch event IDs.

## Risks
The virtual two-slot model is sensitive to descriptor ordering and `same_context()` checks. Bad guest descriptors are rejected, but mismatched schedule-out state returns errors and can desynchronize guest-visible status. CSB mirroring depends on successful GGTT translation of `hws_pga`; invalid translation silently skips guest-memory CSB writes while still updating virtual registers.

## Test and Build Signals
Compile signals include successful resolution of workload and engine APIs. Runtime signals include valid ELSP submissions from a guest, correct context switch interrupts per engine, status pointer movement through the CSB ring, and no errors such as invalid descriptor, full virtual slots, or schedule-out context mismatch.
