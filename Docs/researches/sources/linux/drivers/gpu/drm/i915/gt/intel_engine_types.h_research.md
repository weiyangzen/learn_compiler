# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_types.h

## Purpose
`intel_engine_types.h` defines the core data model for i915 GT engines. It names hardware engine classes and instances, describes the fixed engine id layout, and provides the central `struct intel_engine_cs` used by submission, reset, PM, command parsing, UAPI registration, statistics, and diagnostics code.

## Important APIs/data structures
The file is type-heavy rather than function-heavy. Key definitions include `intel_engine_mask_t`, class constants such as `RENDER_CLASS`, `COPY_ENGINE_CLASS`, `COMPUTE_CLASS`, engine id values such as `RCS0`, `BCS0..BCS8`, `VCS0..VCS7`, `CCS0..CCS3`, and the `VIRTUAL_ENGINES` mask bit. `struct intel_engine_execlists` stores execlist timers, preemption target state, context-status-buffer pointers, pending/inflight request ports, virtual engine queue state, and CSB cursors. `struct intel_engine_cs` is the main engine object and contains identity, UAPI naming, scheduling hooks, request hooks, reset hooks, IRQ hooks, PM state, workarounds, breadcrumbs, status pages, stats, properties, command parser tables, and the embedded execlists state.

## Control flow
The header does not execute control flow directly, but it establishes the callback surface used by the driver. Engine setup code fills function pointers such as `submit_request`, `emit_flush`, `emit_bb_start`, `reset.prepare`, `reset.rewind`, `sanitize`, `resume`, and `release`. Runtime paths then dispatch through those callbacks from request construction, scheduling, reset, PM, and retire flows.

## Dependencies
It depends on Linux list/tree/timer/workqueue/kref/irq_work primitives and i915-local types for GEM, PMU, priorities, selftests, timelines, uncore, wakerefs, workarounds, and SSEU state. It forward-declares many driver structures to avoid dragging in full definitions.

## Integration points
The structure is shared by UAPI registration (`uabi_class`, `uabi_instance`, `uabi_node`), execlists submission (`execlists`), GuC submission (`guc_id`, GuC stats), command parsing (`cmd_hash`, register tables), PM (`wakeref`, heartbeat, `fw_domain`), reset handling, OA/perf grouping, and debug dumps.

## Risks
The main risk is layout and ownership coupling: many subsystems mutate the same engine object under different locks and contexts. The union of `uabi_llist`, `uabi_list`, and `uabi_node` relies on phased initialization. Bitmask constants and engine id ordering must stay consistent with hardware and UAPI assumptions.

## Test/build signals
Build coverage should catch missing type declarations and callback signature mismatches. Runtime signals include engine registration selftests, scheduler capability reporting, request submission, reset paths, PM suspend/resume, command parser operation, and debug dump validity.
