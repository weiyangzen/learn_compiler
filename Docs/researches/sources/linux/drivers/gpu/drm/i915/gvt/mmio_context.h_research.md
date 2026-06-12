# Research: sources/linux/drivers/gpu/drm/i915/gvt/mmio_context.h

## Purpose
This header declares the engine MMIO context switching interface for GVT. It exposes switching, initialization, inhibit-context detection, and inhibit-context restore entry points without pulling implementation details into callers.

## Important APIs/Data Structures
- `intel_gvt_switch_mmio()` switches engine MMIO state from a previous owner to a next owner.
- `intel_gvt_init_engine_mmio_context()` initializes the device-level engine MMIO switch lists.
- `is_inhibit_context()` detects whether an `intel_context` has context restore inhibited.
- `intel_vgpu_restore_inhibit_context()` emits restore commands into an `i915_request`.
- Forward declarations cover `i915_request`, `intel_context`, `intel_engine_cs`, `intel_gvt`, and `intel_vgpu`.

## Control Flow
GVT device init calls the init function after MMIO table setup. Workload scheduling calls the switch function when engine ownership changes. Request setup for inhibit contexts calls the restore function. Callers can use `is_inhibit_context()` to decide whether context-image state must be restored manually.

## Dependencies
The header includes `linux/types.h` and otherwise relies on forward declarations. Its implementation depends on MMIO table state, i915 engine/request/ring structures, and GVT scheduler state.

## Integration Points
- `sched_policy.c` includes this interface indirectly through GVT headers and calls the switch function during vGPU stop.
- Workload scheduler code uses the same switch/restore primitives around context submission.
- `mmio_context.c` defines the functions declared here.

## Risks
The `pre == NULL` and `next == NULL` semantics are meaningful: `pre == NULL` means host-to-vGPU and `next == NULL` means vGPU-to-host. Callers must not pass both as `NULL`. The API assumes callers hold the right scheduler/engine ownership synchronization and runtime-PM context where required by the implementation.

## Test/Build Signals
Compiler checks ensure callers use complete types only in implementation contexts. Runtime signals come from successful engine ownership switches, absence of MMIO switch warnings, and stable guest/host workload execution around scheduling transitions.
