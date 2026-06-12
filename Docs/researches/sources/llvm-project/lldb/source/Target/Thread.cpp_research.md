# Research: sources/llvm-project/lldb/source/Target/Thread.cpp

## Purpose

`Thread.cpp` implements LLDB's core thread object: stop-info management, selected frames, stack-frame caching, thread-plan orchestration, stepping convenience commands, state checkpoints, scripted frame providers, formatting, exception/siginfo access, and thread event broadcasting.

## Important APIs/Data Structures

Key types are `Thread`, `ThreadProperties`, `Thread::ThreadEventData`, `ThreadStateCheckpoint`, `ThreadPlanStack`, `StackFrameList`, `SyntheticStackFrameList`, `StopInfoSP`, `RegisterContextSP`, and `UnwindLLDB`. Property accessors expose stepping avoid regex/libraries, trace enablement, max backtrace depth, and single-thread timeout settings.

## Control Flow

Construction registers the thread with its process-side manager and assigns an index ID. Stop handling flows through `GetPrivateStopInfo`, `GetStopInfo`, `ShouldStop`, `ShouldReportStop`, and `ShouldReportRun`, with completed plans able to override raw stop reasons. Resume handling runs `ShouldResume`, clears completed/discarded plan stacks, notifies plans via `WillResume`, resets stop info when actually resuming, and clears frame caches. User commands queue plans through helpers such as step in, step over, step out, run to address, step until, and scripted plans before calling `Process::Resume`.

## Dependencies

The implementation depends on LLDB breakpoint, process, target, ABI, dynamic loader, language runtime, stop info, register context, stack frame recognizer, scripted frame provider, thread-plan, and unwind components. It also uses generated property metadata from `TargetProperties.inc`.

## Integration Points

`ThreadList` invokes thread stop/report/resume methods. `ThreadPlanStack` stores active, completed, and discarded plans. `ThreadPlanCallFunction` uses checkpoint/restore APIs around expression calls. Scripted frame providers integrate through target descriptors and are guarded against re-entrancy and private-state-thread access.

## Risks

Stop-info caching is keyed to process stop IDs and can go stale if plan completion, virtual stepping, or breakpoint preservation is mishandled. Frame-provider re-entrancy can recurse or deadlock. Register checkpoint/restore failures can corrupt expression-call state. Plan-stack cleanup must avoid discarding controlling plans that should survive.

## Test/Build Signals

Build signals include successful compilation against many Target headers and generated property files. Useful behavioral tests include stepping over breakpoints, virtual inline stepping, expression evaluation with restore, scripted frame providers, selected-frame broadcasts, `thread return`, `jump`, exception reporting, and siginfo retrieval.
