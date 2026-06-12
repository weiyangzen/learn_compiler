# Research: sources/linux/drivers/gpu/drm/radeon/radeon_trace.h

## Purpose
- Defines Radeon ftrace tracepoints for BO creation, command submission, VM activity, fences, and semaphores.
- Provides event payload layouts and formatted output strings consumed by kernel tracing infrastructure.
- Keeps tracepoint declarations centralized for use across Radeon source files.

## Important APIs/Data Structures
- `TRACE_EVENT(radeon_bo_create)` records BO pointer and page count.
- `TRACE_EVENT(radeon_cs)` records ring, IB dword count, and outstanding fence count.
- VM events include `radeon_vm_grab_id`, `radeon_vm_bo_update`, `radeon_vm_set_page`, and `radeon_vm_flush`.
- `DECLARE_EVENT_CLASS(radeon_fence_request)` backs `radeon_fence_emit`, `radeon_fence_wait_begin`, and `radeon_fence_wait_end`.
- `DECLARE_EVENT_CLASS(radeon_semaphore_request)` backs `radeon_semaphore_signale` and `radeon_semaphore_wait`.

## Control Flow
- Including this header normally declares tracepoints; including it once with `CREATE_TRACE_POINTS` emits definitions.
- Each event specifies prototype, argument list, trace entry fields, fast assignment, and printk formatting.
- The bottom include of `<trace/define_trace.h>` must remain outside the include guard per Linux tracepoint convention.

## Dependencies
- Depends on Linux tracepoint macros, integer types, and stringification.
- Depends on DRM file/device structures for the fence event's primary minor index.
- References Radeon types and helpers such as `struct radeon_bo`, `struct radeon_cs_parser`, `struct radeon_bo_va`, `struct radeon_semaphore`, and `radeon_fence_count_emitted()`.

## Integration Points
- `radeon_trace_points.c` instantiates these events.
- Ring, semaphore, VM, fence, BO, and CS code can call generated `trace_radeon_*` functions.
- Trace output supports hang, VM mapping, and synchronization analysis without adding ad hoc logging.

## Risks
- Event field types are part of the tracing ABI; changing names or formats can break tooling.
- Trace payloads dereference structures supplied by callers, so events must be emitted while referenced fields are valid.
- The event name `radeon_semaphore_signale` is misspelled but must match users and generated trace symbols.
- `TRACE_INCLUDE_PATH` must point back to this file correctly for out-of-tree or generated trace builds.

## Test/Build Signals
- Build success validates trace macro syntax and all referenced struct fields.
- Runtime signals are visible events under ftrace/perf for BO creation, CS submission, VM updates, fence waits, and semaphore waits/signals.
