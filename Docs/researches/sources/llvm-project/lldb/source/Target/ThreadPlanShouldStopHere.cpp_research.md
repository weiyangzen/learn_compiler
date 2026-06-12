# Research: sources/llvm-project/lldb/source/Target/ThreadPlanShouldStopHere.cpp

## Purpose

`ThreadPlanShouldStopHere.cpp` provides reusable callback policy for deciding whether a stepping plan should stop in the current frame or queue another plan to move out of undesirable code.

## Important APIs/Data Structures

`ThreadPlanShouldStopHere` stores callback function pointers, a baton, the owning `ThreadPlan`, and flags such as avoid-no-debug and step-out-past-thunks. It uses `FrameComparison` to distinguish stepping into younger frames, out to older frames, or same-parent movement.

## Control Flow

`InvokeShouldStopHereCallback` calls the configured predicate and logs the current PC. The default predicate avoids frames without debug info for configured step-in/step-out cases, skips language runtime thunks while stepping out, and always avoids line-zero locations. The default step-from-here callback either queues a step-in-range through line-zero code or queues a step-out plan with should-stop callbacks disabled.

## Dependencies

The implementation depends on symbols, language runtimes, register contexts, threads, status, logging, frame symbol contexts, and the thread plan queueing APIs for step-in-range and step-out.

## Integration Points

`ThreadPlanStepInRange` inherits from this helper and installs customized callbacks that add target-function and avoid-list checks. Step-over and step-out style plans can reuse the same callback structure to avoid runtime thunks or no-debug frames.

## Risks

Line-zero and no-debug skipping can step farther than a user expects. Runtime thunk detection depends on language runtime accuracy. The default step-from-here callback can queue nested plans, so callers must treat status and returned plan ownership carefully.

## Test/Build Signals

Tests should cover no-debug stepping policy, line-zero ranges, language runtime thunks, custom callbacks, and fallback step-out queueing. Build signals include availability of thread queueing APIs and language runtime symbol classification.
