# Research: sources/libunwind/src/ia64/Gis_signal_frame.c

## Purpose
- This file implements IA-64 `unw_is_signal_frame()`, a query that identifies whether the current cursor describes a signal trampoline or related ABI-marked interruption frame.
- It does so by reusing the unwind-descriptor parser rather than relying only on ad hoc instruction-pattern matching.

## Important APIs/Data Structures
- The exported API is `unw_is_signal_frame(unw_cursor_t *cursor)`.
- It uses `ia64_fetch_proc_info()`, `ia64_create_state_record()`, and `ia64_free_state_record()` to obtain an `ia64_state_record` and inspect its `abi_marker` field.

## Control Flow
- The function fetches procedure info for the current IP, builds a state record, treats any nonzero ABI marker as a signal frame, then frees the temporary state record before returning the result.
- Errors in proc-info fetch or state-record creation are returned directly instead of being converted to a boolean answer.

## Dependencies
- The file depends on `unwind_i.h` plus the parser and proc-info code paths that understand IA-64 unwind descriptors well enough to synthesize `abi_marker` values.
- It assumes the current ABI-marker scheme remains the canonical way to tag Linux signal trampolines, Linux interrupt frames, and HP-UX signal frames.

## Integration Points
- Users of the public libunwind API can call this before deciding how to interpret scratch registers or whether signal-mask restoration semantics may apply.
- Internally it shares parser infrastructure with stepping rather than duplicating signal-frame recognition logic, so it tracks the same ABI-marker interpretation as the main unwind path.

## Risks
- The heuristic is intentionally broad: any nonzero ABI marker is treated as a signal frame. That works with current marker conventions but can overclassify if new marker types are added.
- Because the function reparses unwind state, it is slower than simple structural checks and inherits parser failure modes.

## Test/Build Signals
- A runtime success signal is that known signal trampolines report nonzero while normal call frames report zero without disturbing cursor state.
- The file has no self-test scaffolding; its behavior is coupled to the parser's ABI-marker coverage and whatever integration tests exercise signal unwinding.
