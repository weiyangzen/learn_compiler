# Research: sources/llvm-project/lldb/source/API/SBThreadPlan.cpp

## Purpose

`SBThreadPlan.cpp` implements the public wrapper for LLDB thread plans. It exposes scripted plan construction, plan state, stop behavior, descriptions, and helper APIs for queuing common sub-plans from an existing plan.

## Important APIs and Data Structures

- `SBThreadPlan` stores a weak pointer to a private `ThreadPlan`.
- Constructors wrap an existing plan or create `ScriptedThreadPlan` instances from an `SBThread`, class name, and optional structured-data dictionary.
- State APIs include `SetPlanComplete()`, `IsPlanComplete()`, `IsPlanStale()`, `IsValid()`, `GetStopOthers()`, and `SetStopOthers()`.
- Queueing APIs create step-over-range, step-in-range, step-out, single-instruction, run-to-address, and scripted child plans.
- `GetThread()` returns the owning `SBThread`; `GetDescription()` delegates to the private plan.

## Control Flow

Methods lock the weak pointer through `GetSP()` and either forward to the private plan or return neutral defaults. Scripted constructors validate the source thread and package class metadata. Queueing helpers obtain the current plan's thread, translate `SBAddress` values to private `Address`/`AddressRange`, compute symbol context where needed, call the corresponding `Thread::QueueThreadPlan...` method, propagate `Status` into `SBError`, and mark successfully created child plans private.

## Dependencies

The file depends on `SBThread`, `SBThreadPlan`, `SBAddress`, `SBStructuredData`, `SBStream`, `SBFrame`, `SBProcess`, private `Thread`, `ThreadPlan`, `ScriptedThreadPlan`, thread-plan step subclasses, `ScriptedMetadata`, `StructuredData`, `SymbolContext`, and process/target support.

## Integration Points

Thread plans are created by `SBThread` stepping APIs and by scripted stepping extensions. This file exposes enough plan control for scripted plans to compose built-in stepping behavior while preserving the private scheduler's ownership of execution.

## Risks

The weak pointer can expire, causing many APIs to report completed, stale, or invalid defaults. Queueing helpers assume valid addresses and stack frames; invalid inputs generally yield empty plans. The file notes that queuing sub-plans should be restricted to scripted plan methods, but enforcement is not implemented here. Incorrect private marking or stop-other settings can alter debugger resume behavior.

## Test/Build Signals

Tests should cover scripted plan creation, child plan queueing, stale/complete state, stop-other flags, invalid weak-pointer behavior, and error propagation from failed plan construction. Build signals include compatibility with private thread-plan queue APIs and structured-data metadata.
