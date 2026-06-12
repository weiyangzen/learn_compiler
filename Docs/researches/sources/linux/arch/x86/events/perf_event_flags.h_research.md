# Research: sources/linux/arch/x86/events/perf_event_flags.h

## Purpose
This file is the canonical list of x86-private `hw_perf_event.flags` bits. It is included by `perf_event.h` to generate the `PERF_X86_EVENT_*` enum values used throughout the x86 perf backend.

## Important APIs/Data Structures
- The file is macro-driven rather than standalone: each line is a `PERF_ARCH(name, value)` expansion.
- Flags cover PEBS variants, exclusivity, dynamic constraints, auto reload, topdown accounting, AMD BRS, branch-counter support, and privilege handling.

## Control Flow
- `perf_event.h` includes this file once while `PERF_ARCH` maps to enum members and again while `PERF_ARCH` maps to static assertions.
- Callers do not include this file directly for logic; they consume the resulting enum constants from `perf_event.h`.

## Dependencies
- Depends entirely on the including file defining `PERF_ARCH`.
- Has no direct includes or standalone declarations.

## Integration Points
- Used by event setup helpers such as topdown detection, PEBS mode handling, branch-stack requirements, and exclusivity accounting.
- Extends the generic perf event flag namespace with x86-only semantics while staying under `PERF_EVENT_FLAG_ARCH`.

## Risks
- Changing a bit value silently changes semantics across the whole x86 perf stack.
- Adding a flag without updating users can leave dead feature plumbing.
- The list is compact but tightly coupled to scheduler logic, PEBS handling, and branch capture paths elsewhere.

## Test/Build Signals
- The second inclusion in `perf_event.h` enforces that every value stays within the architectural flag space.
- Runtime validation comes indirectly from perf event behavior that depends on these bits, especially PEBS, branch-stack, and topdown event paths.
