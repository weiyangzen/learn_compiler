# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepRange.h

## Purpose

`ThreadPlanStepRange.h` declares the abstract base for stepping within one or more address ranges. It provides shared range membership, frame comparison, disassembly, and fast branch-breakpoint support.

## Important APIs and Data Structures

- `ThreadPlanStepRange` derives from `ThreadPlan`.
- Constructor records plan kind/name, thread, initial range, symbol context, run mode, and given-ranges-only mode.
- APIs include `ValidatePlan()`, `ShouldReportStop()`, `StopOthers()`, `GetPlanRunState()`, `MischiefManaged()`, `DidPush()`, `IsPlanStale()`, and `AddRange()`.
- Protected helpers include `InRange()`, `CompareCurrentFrameToStartFrame()`, `InSymbol()`, `GetDisassembler()`, `SetNextBranchBreakpoint()`, and next-branch breakpoint cleanup/explanation.

## Control Flow

Derived plans decide `ShouldStop()`, while the base tracks whether execution remains in the requested ranges and start frame. If fast stepping is possible, it sets a breakpoint at the next branch rather than single-stepping each instruction. Completed fast-step breakpoints can explain stops.

## Dependencies

The header depends on `AddressRange`, `StackID`, `Thread`, `ThreadPlan`, `ThreadPlanShouldStopHere`, disassembler/instruction types, breakpoints, stop infos, and `SymbolContext`.

## Integration Points

Step-in and step-over range plans inherit this base. It interacts with disassembly, breakpoint creation, thread run modes, and frame comparison logic.

## Risks

Address ranges, symbol contexts, and stack ids must remain coherent after code motion, tail calls, or inline frames. Fast-step breakpoints must be cleared reliably to avoid stray stops.

## Test/Build Signals

Signals include correct range membership checks, next-branch breakpoint stop attribution, fallback single-step behavior, and stale detection when frame/PC no longer matches the original plan.
