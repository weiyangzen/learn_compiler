# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepOverRange.cpp

## Purpose
`ThreadPlanStepOverRange.cpp` implements source/range step-over behavior. It keeps execution within a selected address range or source line, steps over calls, handles inline-frame edge cases, and queues helper plans when execution enters callees, trampolines, or no-debug code.

## Important APIs and data structures
- `ThreadPlanStepOverRange` derives from `ThreadPlanStepRange`, `ThreadPlanShouldStopHere`, and `TimeoutResumeAll`.
- `m_run_mode` records whether other threads should stop, run, or resume during stepping.
- `SetupAvoidNoDebug()` sets `ThreadPlanShouldStopHere` flags for step-out and step-in no-debug avoidance.
- `IsEquivalentContext()` compares symbol contexts with optional language-plugin frame comparison.
- The base-class range state includes `m_address_ranges`, `m_next_branch_bp_sp`, `m_stack_id`, and `m_no_more_plans`.

## Control flow
Construction initializes range state, stepping policy, timeout support, and no-debug avoidance flags. `ShouldStop()` logs the current PC, clears an explained next-branch breakpoint, compares the current frame to the start frame, and then chooses between continuing in range, queuing step-through trampoline logic, queuing step-out from a callee, stepping through remaining inline code, or consulting should-stop-here callbacks. If no child plan is queued, it marks itself complete. `DoPlanExplainsStop()` claims trace stops and internal next-range breakpoints but leaves crashes, signals, and user breakpoints to higher plans. `DoWillResume()` adjusts the stepping range when stepping over an inlined function in an inline stack and uses timeout-based resume when only this thread is being controlled.

## Dependencies
The implementation depends on symbol debug-info classes (`Block`, `CompileUnit`, `Function`, `LineTable`), `Language` plugins, `Process`, `RegisterContext`, `Target`, `Thread`, `ThreadPlanSingleThreadTimeout`, `ThreadPlanStepOut`, `ThreadPlanStepThrough`, and LLDB step logging. It relies on base-class range disassembly and breakpoint helpers from `ThreadPlanStepRange`.

## Integration points
This is the main step-over plan for source-level stepping. It integrates with language plugins for context equivalence, `ThreadPlanShouldStopHere` for policy decisions, `ThreadPlanStepThrough` for trampolines/stubs, `ThreadPlanStepOut` for callees, and `TimeoutResumeAll` for single-thread stepping fairness.

## Risks
The plan is sensitive to debug-info quality. The file contains explicit workarounds for incorrect inline ranges and source-file changes inside one function. Fast stepping depends on internal next-branch breakpoints and disassembly; if branch analysis fails, behavior falls back to slower instruction stepping. Thread run-mode decisions must avoid deadlocks when calls in a range might require other threads to run.

## Test/build signals
Tests should cover stepping over a normal source line, calls, inlined functions, trampolines, no-debug callees, source lines with multiple address ranges, and user breakpoints overlapping internal next-branch breakpoints. Build signals include successful linkage with Target, Symbol, Language, and thread timeout support.
