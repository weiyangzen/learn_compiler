# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/events.c

## Purpose
This file implements runtime enable/disable of individual hyp trace events by updating the linker-emitted `hyp_event_id` array through a temporary fixmap mapping.

## Important APIs/Data Structures
- The sole function is `__tracing_enable_event(unsigned short id, bool enable)`.
- It operates on `struct hyp_event_id` entries between `__hyp_event_ids_start` and `__hyp_event_ids_end`.

## Control Flow
- The function bounds-checks the requested event ID against the linker-defined array.
- It maps the physical location of the target event's `enabled` atomic with `hyp_fixmap_map()`, updates it, and then unmaps the fixmap.

## Dependencies
- Depends on `nvhe/mm.h` for fixmap helpers and `nvhe/trace.h` for the event structures and declarations.

## Integration Points
- This is part of the EL2 tracing control plane used by the host to turn specific hyp events on or off.

## Risks
- Event indexing assumes stable linker ordering between definition and control paths.
- Fixmap misuse would affect tracing control rather than guest execution, but still touches privileged mapping infrastructure.

## Test/Build Signals
- Returns `-EINVAL` for out-of-range IDs.
- Functional validation comes from event-selective tracing behavior when EL2 tracing is enabled.
