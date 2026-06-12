# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepThrough.cpp

## Purpose
`ThreadPlanStepThrough.cpp` implements stepping through trampolines and prologues. It asks the dynamic loader and language runtimes for specialized subplans and sets a backstop breakpoint at the frame LLDB expects to return to.

## Important APIs and data structures
- `ThreadPlanStepThrough` derives from `ThreadPlan` with kind `eKindStepThrough`.
- `m_sub_plan_sp` stores the current dynamic-loader or language-runtime plan.
- `m_return_stack_id` records the frame to return to.
- `m_backstop_bkpt_id` and `m_backstop_addr` identify the temporary backstop breakpoint.
- `LookForPlanToStepThroughFromCurrentPC()` discovers a new subplan at the current PC.

## Control flow
Construction asks the dynamic loader first, then language runtimes, for a step-through plan. If one is found, it resolves the return frame, creates an internal `step-through-backstop` breakpoint, and records the start PC. `DidPush()` pushes the subplan. `ShouldStop()` completes when the backstop is hit, when no subplan exists, or when no further trampoline plan is found after a successful subplan. If a subplan fails, the plan continues toward the backstop when possible. `HitOurBackstopBreakpoint()` validates both the breakpoint site and the expected stack ID. Destruction and completion remove the backstop breakpoint.

## Dependencies
The file uses `Breakpoint`, `DynamicLoader`, `LanguageRuntime`, `Process`, `RegisterContext`, `Target`, `StopInfo`, `StackID`, and LLDB logging. It depends on runtime and loader plugins to supply the actual trampoline-specific logic.

## Integration points
Step-over and step-range plans queue this plan when execution appears to enter a trampoline or stub. Dynamic loader and language runtime plugins provide subplans through `GetStepThroughTrampolinePlan()`. The plan reports `eStateRunning`, because trampoline traversal often runs to a breakpoint rather than single-stepping one instruction at a time.

## Risks
The plan is invalid without both a subplan and a backstop breakpoint. If the return stack ID cannot be found or the backstop hardware breakpoint cannot resolve, validation fails. Chained trampolines rely on repeated discovery at the new PC; missing plugin support can make LLDB stop earlier than desired.

## Test/build signals
Tests should cover dynamic-loader trampolines, language-runtime trampolines, chained step-through plans, failed subplans falling back to the backstop, and hardware breakpoint validation. Build signals include linking with DynamicLoader, LanguageRuntime, and breakpoint APIs.
