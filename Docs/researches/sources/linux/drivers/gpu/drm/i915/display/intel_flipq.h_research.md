# Research: sources/linux/drivers/gpu/drm/i915/display/intel_flipq.h

## Purpose
Declares the DMC flip queue interface used by display code that initializes, enables, disables, resets, schedules, and debugs flip queue entries.

## Important APIs/Data Structures
- Exposes support/init/reset, enable/disable, `intel_flipq_add()`, execution-time query, DMC halt/unhalt helpers, and dump.
- Forward declares `intel_dsb_id`, `intel_flipq_id`, `pipe`, CRTC/state/display, and DSB objects.

## Control Flow
No executable control flow. The call order implied by the interface is: test support, init after DMC firmware load, reset per pipe, enable with CRTC state, add scheduled DSB entries while active, and disable/reset during teardown.

## Dependencies
Only Linux types and forward declarations. Implementation depends on DMC, DSB, and display timing code.

## Integration Points
Included by CRTC/commit code that schedules display updates through pipe DMC firmware and by debug paths that dump queue contents.

## Risks
Callers must pass a queue ID matching the DSB payload type and only use the interface on supported platforms. Scheduling with stale CRTC or DSB state can corrupt queue contents.

## Test/Build Signals
Compile coverage in flipq-enabled display paths. Runtime coverage through queue initialization, add, dump, preempt, and disable paths on platforms with DMC flip queue support.
