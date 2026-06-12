# Research: sources/linux/drivers/gpu/drm/i915/gvt/mmio_context.c

## Purpose
This file saves, restores, and switches engine-specific MMIO context when GPU engine ownership moves between host and vGPUs or between vGPUs. It also restores in-context MMIO through LRI commands for inhibit contexts, handles GEN9 MOCS state, and performs pending TLB invalidation on context switches.

## Important APIs/Data Structures
- `struct engine_mmio` describes one engine register to switch: engine id, register, write mask, whether it lives in context state, and saved host value.
- `gen8_engine_mmio_list` and `gen9_engine_mmio_list` enumerate switched engine registers by platform.
- `gen9_render_mocs` caches host MOCS and L3CC state for restoration.
- `intel_vgpu_restore_inhibit_context()` emits MI commands to restore tracked context MMIO and render MOCS into an inhibit context request.
- `is_inhibit_context()` checks the LRC context-control inhibit bit.
- `intel_gvt_switch_mmio()` wraps forcewake and calls the switch path.
- `intel_gvt_init_engine_mmio_context()` selects register lists and marks in-context MMIO in the global MMIO table.

## Control Flow
During GVT init, `intel_gvt_init_engine_mmio_context()` selects GEN8 or GEN9 MMIO lists, assigns TLB and MOCS offset tables, counts in-context registers per engine, and marks those MMIOs as saved/restored in context. On an engine switch, `intel_gvt_switch_mmio()` obtains forcewake, then `switch_mmio()` saves the previous owner register values into its virtual MMIO buffer or into host saved values, computes the next owner's values, writes hardware registers, traces the switch, and handles pending TLB invalidation.

GEN9 MOCS switching is special-cased in `switch_mocs()`, which lazily snapshots host MOCS state and writes only changed MOCS/L3CC values. For inhibit contexts, `intel_vgpu_restore_inhibit_context()` emits MI arbitration disable, LRI register/value pairs for context MMIO, render MOCS control, render MOCS L3CC, and then arbitration enable.

## Dependencies
The file depends on DRM print helpers, Intel GMD misc regs, engine/register/ring command headers, GVT state, i915 request/ring APIs, uncore forcewake access, wait helpers, and tracepoints. It is coordinated with the scheduler policy, workload scheduler, MMIO table initialization, and command submission code that creates requests.

## Integration Points
- `sched_policy.c` calls `intel_gvt_switch_mmio(vgpu, NULL, engine)` when stopping a vGPU that owns an engine.
- Workload scheduling paths call the switch API when changing engine ownership.
- `handlers.c` uses MMIO attributes that this file marks for in-context save/restore.
- Request construction for inhibit contexts calls `intel_vgpu_restore_inhibit_context()`.

## Risks
Hardware register switching requires forcewake and correct engine ownership locking; missing either can corrupt host/vGPU state. In-context registers must not be redundantly restored unless the context inhibit bit requires it. GEN9 MOCS handling has platform-specific exceptions and host fallback state, so incomplete initialization can break cache policy. TLB invalidation waits in atomic context with a timeout; failures leave stale translations and emit vGPU errors.

## Test/Build Signals
Build signals cover MI command macros, engine ids, and register tables. Runtime validation should watch `trace_render_mmio`, TLB invalidation timeout messages, guest workload execution across vGPU switches, host workload recovery after switching to `NULL`, and inhibit-context request submission on GEN9 render.
