# Research: sources/llvm-project/lldb/source/Target/ThreadPlanCallFunction.cpp

## Purpose

`ThreadPlanCallFunction.cpp` implements a private controlling plan for calling a function in the inferior process, restoring thread state afterward, and collecting a return value when possible.

## Important APIs/Data Structures

Key state includes the target function address, entry/start address, synthetic call stack pointer, ABI, subplan, stored `ThreadStateCheckpoint`, exception breakpoint bookkeeping, real stop info, return value object, and expression-call options such as stop-others, unwind-on-error, ignore-breakpoints, debug execution, and trap-exceptions.

## Control Flow

Construction calls `ConstructorSetup`, validates process/ABI, sets exception breakpoints if needed, computes a stack location, validates readable memory, obtains the target entry point, and checkpoints thread registers/stop state. The normal constructor then asks the ABI to prepare a trivial call. `DidPush` clears outstanding stop info and queues a private `ThreadPlanRunToAddress` subplan to the entry point. Stop explanation handles subplan completion, internal breakpoints, user breakpoints, interrupts, exception breakpoints, fork events, and unwind-on-error policy. Takedown restores registers, saves stop address/real stop info, clears breakpoints, sets completion, and extracts return value on success.

## Dependencies

The plan depends on breakpoint sites, `Address`, register dumping, object/module support, `ABI`, language runtimes, `Process`, `RegisterContext`, `StopInfo`, `Target`, `Thread`, and `ThreadPlanRunToAddress`.

## Integration Points

`Thread` checkpoint/restore APIs preserve state across the injected call. `ThreadPlanRunToAddress` does the actual run-to-return-address mechanism. Language runtimes provide exception catch breakpoints. ABI hooks prepare arguments and decode return values.

## Risks

Bad stack selection, unreadable stack memory, ABI preparation failure, or restore failure can corrupt inferior state. Breakpoint handling is delicate: internal breakpoints should not leak to the user, ignored user breakpoints must be overridden, and exception breakpoints must force failure and unwind when requested.

## Test/Build Signals

Important tests include successful trivial calls, calls with arguments/return values, breakpoints inside expressions with ignore on/off, exception trapping, unwind-on-error behavior, interrupted expression calls, and register restoration after constructor or execution failure.
