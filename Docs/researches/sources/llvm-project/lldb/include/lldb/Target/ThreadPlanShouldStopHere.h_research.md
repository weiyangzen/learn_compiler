# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanShouldStopHere.h

## Purpose

`ThreadPlanShouldStopHere.h` defines a reusable callback mix-in for thread plans that reach a nominal stop point but may need to step out or continue based on frame comparison and policy flags.

## Important APIs and Data Structures

- `ThreadPlanShouldStopHere` is constructed with an owning `ThreadPlan`.
- `ThreadPlanShouldStopHereCallbacks` stores optional `should_stop_here_callback` and `step_from_here_callback` function pointers and can clear them.
- Flags include `eAvoidInlines`, `eStepInAvoidNoDebug`, `eStepOutAvoidNoDebug`, and `eStepOutPastThunks`.
- Public methods set/clear callbacks, invoke the stop callback, check whether to queue a step-out plan, and expose mutable/const `Flags`.
- Protected defaults implement generic stop-here and step-from-here behavior; subclasses implement `SetFlagsToDefault` and can override `QueueStepOutFromHerePlan`.

## Control Flow

A stepping plan inherits from this helper and sets default flags in its constructor. In `ShouldStop`, when it would normally stop, it calls `InvokeShouldStopHereCallback` with a frame comparison. The callback can approve stopping or request a step-from-here action. The default step-from-here path queues a step-out plan through `QueueStepOutFromHerePlan`, letting step-in plans avoid inline frames, no-debug functions, or thunks.

## Dependencies

The header depends on `ThreadPlan.h`, callback typedefs from LLDB private declarations, `Flags`, `Status`, frame comparison enums, and thread-plan shared pointers.

## Integration Points

Step-in and step-out style plans use this helper to implement user settings such as avoiding code without debug info or stepping past thunks. It queues further `ThreadPlan` instances on the owning plan's thread and participates in normal plan-stack stop handling.

## Risks

Callbacks receive a raw baton and owner pointer, so lifetime and type discipline are caller responsibilities. Default callbacks must match user stepping settings, or stepping can appear to skip too much or stop in unwanted frames. Queued step-out plans must preserve control of the original stepping plan when appropriate.

## Test/Build Signals

Build signals include stepping plans compiling with this mix-in and callback typedefs. Runtime signals include step-in avoiding no-debug code when requested, step-out avoiding no-debug code and thunks, inline-frame avoidance matching flags, custom callbacks replacing defaults safely, and status errors when step-from-here cannot queue a plan.
