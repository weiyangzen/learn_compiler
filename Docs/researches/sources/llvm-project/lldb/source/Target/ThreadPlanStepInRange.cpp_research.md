# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepInRange.cpp

## Purpose

`ThreadPlanStepInRange.cpp` implements source-level step-in through an address range, with logic for stepping into calls, skipping avoid-listed functions/libraries, stepping through trampolines, handling inline virtual steps, and optionally skipping prologues.

## Important APIs/Data Structures

`ThreadPlanStepInRange` derives from `ThreadPlanStepRange` and `ThreadPlanShouldStopHere`. Important state includes default should-stop flags, avoid regex, step-into target name, subplan pointer, virtual-step state, status, range context, and branch-breakpoint helpers inherited from the step-range base.

## Control Flow

`ShouldStop` first handles completed subplans and virtual inline steps. It compares the current frame to the starting frame: older or same-parent frames can queue step-through or should-stop-here step-out plans; equal frames inside the original symbol continue through the range or complete; younger frames may queue step-through, should-stop-here step-out, or prologue-skipping run-to-address. If no subplan is queued, the plan completes. `DoWillResume` can satisfy an inline step by decrementing current inlined depth, setting trace stop info, and avoiding an actual resume.

## Dependencies

The plan depends on architecture, module, function/symbol metadata, process/target/thread/register context, section load list, step-out and step-through plans, regular expressions, logging, and streams.

## Integration Points

`Thread::StepIn` and `Thread::QueueThreadPlanForStepInRange` create this plan. `ThreadPlanShouldStopHere` supplies default avoidance policy, while this file adds target-function matching and `target.process.thread.step-avoid-*` settings. `ThreadPlanRunToAddress` is used to skip function prologues.

## Risks

Frame comparison and inline-depth handling are subtle; incorrect classification can stop too early or step out unexpectedly. Avoid regex/library settings may skip intended targets. Branch-breakpoint stepping must clear stale breakpoints. Prologue skipping depends on function/symbol metadata and architecture plugin behavior.

## Test/Build Signals

Tests should cover stepping into a named target, avoiding `std::` or configured libraries, no-debug stepping policy, line-zero code, runtime trampolines, inline function virtual stepping, prologue skipping, branch-breakpoint fast stepping, and stops for unrelated breakpoints/signals.
