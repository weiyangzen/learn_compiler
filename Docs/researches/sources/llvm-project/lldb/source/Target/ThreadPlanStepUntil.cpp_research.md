# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepUntil.cpp

## Purpose
`ThreadPlanStepUntil.cpp` implements "run until" behavior for a set of target addresses, with a return-address breakpoint as a backstop if the current frame exits first.

## Important APIs and data structures
- `ThreadPlanStepUntil` derives from `ThreadPlan` with kind `eKindStepUntil`.
- `m_until_points` maps target addresses to internal breakpoint IDs.
- `m_return_bp_id` and `m_return_addr` represent the step-out backstop.
- `m_stack_id` identifies the frame where the until operation started.
- `m_should_stop`, `m_ran_analyze`, and `m_explains_stop` cache `AnalyzeStop()` decisions.

## Control flow
Construction resolves the selected frame, records its PC and stack ID, creates a return breakpoint in the caller frame, and creates one internal breakpoint for each until address. `ValidatePlan()` rejects unresolved hardware breakpoints, a missing return breakpoint, or invalid until breakpoint IDs. `AnalyzeStop()` runs once per stop and decides whether an internal breakpoint belongs to this plan, whether the stack depth is correct, whether recursive hits should auto-continue, and whether the plan explains the stop. `DoWillResume()` enables internal breakpoints and resets cached analysis. `WillStop()` disables them. `MischiefManaged()` clears all breakpoints after completion.

## Dependencies
This file uses `Breakpoint`, `SymbolContextScope`, `Process`, `RegisterContext`, `StopInfo`, `Target`, `StackID`, and LLDB step logging. It relies on breakpoint-site constituent counts to avoid masking user breakpoints at the same address.

## Integration points
The plan integrates with source-level "until" commands and the Target breakpoint machinery. It uses normal thread-plan callbacks to claim or decline stops, and it keeps internal breakpoints disabled while the process is stopped to avoid exposing implementation details.

## Risks
The return-breakpoint path declares `StackID cur_frame_zero_id` and compares it without assigning the current frame's stack ID, which is a source-visible correctness risk. The file also has a TODO for inline functionality, so inline frames are not handled as carefully as in step-out. Recursive hits at until addresses depend on stack-ID comparisons and symbol-context equality, both of which can be affected by unwind/debug-info quality.

## Test/build signals
Tests should cover running until one address, multiple addresses, stepping out before an until point, recursive hits at an until breakpoint, user breakpoints sharing an until point, and inline-frame limitations. Build signals include successful compilation with breakpoint and symbol-context APIs.
