# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_execlists_submission.h

## Purpose
`intel_execlists_submission.h` exposes the public entry points for the execlists submission backend.

## Important APIs/data structures
The header declares schedule status enum values `INTEL_CONTEXT_SCHEDULE_IN`, `INTEL_CONTEXT_SCHEDULE_OUT`, and `INTEL_CONTEXT_SCHEDULE_PREEMPTED`. It exposes `intel_execlists_submission_setup()` for engine initialization, `intel_execlists_show_requests()` and `intel_execlists_dump_active_requests()` for diagnostics, and `intel_engine_in_execlists_submission_mode()` for backend detection.

## Control flow
Engine setup code calls `intel_execlists_submission_setup()` to install tasklets, timers, register pointers, callbacks, and execlists-specific state. Debug and error paths call the show/dump helpers after submission is active.

## Dependencies
It includes only Linux list/types headers and forward-declares `drm_printer`, `i915_request`, `intel_context`, `intel_engine_cs`, and `intel_gt`, making it a narrow declaration surface.

## Integration points
The declared setup function connects generic engine creation to the execlists backend. Diagnostic helpers are integrated with hangcheck, error capture, and debugfs-style request printing.

## Risks
Callers must not use the dump helpers without initialized scheduler and execlists state. Backend detection must remain consistent with the tasklet/callback setup in the implementation.

## Test/build signals
Compilation catches signature drift. Runtime signals include successful engine initialization, debug dump output, and tests that distinguish execlists-backed engines from GuC or other backends.
