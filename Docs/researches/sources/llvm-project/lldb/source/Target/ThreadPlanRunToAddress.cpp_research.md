# Research: sources/llvm-project/lldb/source/Target/ThreadPlanRunToAddress.cpp

## Purpose

`ThreadPlanRunToAddress.cpp` implements a thread plan that resumes until the thread reaches one of a set of target addresses, using temporary thread-specific breakpoints.

## Important APIs/Data Structures

The plan stores `m_stop_others`, `m_addresses`, and matching breakpoint IDs in `m_break_ids`. It tracks unresolved hardware breakpoint setup through the inherited `m_could_not_resolve_hw_bp`.

## Control Flow

Constructors normalize one or more addresses to opcode load addresses and call `SetInitialBreakpoints`. Each temporary breakpoint is created by the target, bound to the plan's thread ID, and labeled `run-to-address`. Validation checks hardware-breakpoint resolution and missing breakpoint IDs. `DoPlanExplainsStop`, `ShouldStop`, and `MischiefManaged` all use `AtOurAddress`, which compares the current PC against the normalized address list. Completion removes all temporary breakpoints.

## Dependencies

The file depends on `Process`, `RegisterContext`, `Target`, `Thread`, logging, and streams. It uses target breakpoint creation/removal APIs and register-context PC reads.

## Integration Points

`ThreadPlanCallFunction` uses this plan as a private subplan to run injected calls back to the target entry/start address. `Thread::QueueThreadPlanForRunToAddress` exposes it to other stepping logic such as prologue skipping in `ThreadPlanStepInRange`.

## Risks

Temporary breakpoint cleanup is critical; missed removal can leave hidden breakpoints in the target. Address normalization must match architecture opcode behavior. Hardware breakpoint failure is captured only during validation, so callers must honor validation status.

## Test/Build Signals

Tests should cover single and multiple addresses, breakpoint cleanup on completion/destruction, invalid breakpoint creation, hardware breakpoint failure, stop-others behavior, and architecture-specific opcode load address normalization.
