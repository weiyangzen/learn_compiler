# Research: sources/llvm-project/lldb/include/lldb/Target/Thread.h

## Purpose

`Thread.h` defines LLDB's abstract thread object: per-thread settings, event data, stop and resume state, stack-frame access, register context creation, thread-plan orchestration, expression-call checkpoints, queue/runtime metadata, synthetic frame-provider state, and execution-context integration.

## Important APIs and Data Structures

- `ThreadProperties` exposes step filters, trace enablement, step-in/out no-debug avoidance, max backtrace depth, and single-thread timeout settings.
- `Thread` derives from `ThreadProperties`, `UserID`, `ExecutionContextScope`, `Broadcaster`, and `enable_shared_from_this`.
- `ThreadEventData` carries a thread and optional `StackID` through thread broadcaster events.
- `ThreadStateCheckpoint` stores stop info, completed-plan checkpoint, register backup, inline-frame state, and unexecuted-breakpoint state for expression/function-call restoration.
- Stop/resume APIs include `SetResumeState`, `ShouldResume`, `WillResume`, `DidResume`, `DidStop`, `RefreshStateAfterStop`, `ShouldStop`, `ShouldReportStop`, `ShouldReportRun`, stop-info getters/setters, and private/public stop-info calculation.
- Stack/register APIs include frame count/index/ID access, selected-frame management, `GetRegisterContext`, `CreateRegisterContextForFrame`, `ClearStackFrames`, return-from-frame, jump-to-line, trace dumping, and formatted thread dumps.
- Thread-plan APIs queue base, single-instruction, step-over/in/out, step-through, run-to-address, step-until, scripted step, and generic plans; inspect current/completed plans; discard plans; and unwind expression plans.
- Synthetic frame-provider APIs load descriptors, retrieve provider descriptors by frame-list ID, manage active provider frame lists, and expose provider chains.

## Control Flow

A process plugin creates concrete `Thread` subclasses and implements register context, stack refresh, and stop-info calculation. Before resume, thread-plan logic decides the temporary resume state and may queue step-over-breakpoint plans. On stop, the thread calculates private stop info, asks plans whether they explain and should report the stop, updates completed/discarded plans, and lazily computes public stop info for clients. Stack frames are lazily built and may be transformed through target-registered synthetic frame providers.

## Dependencies

The header depends on user settings, host threads, execution contexts, register checkpoints, stack frame lists, synthetic frame providers, broadcaster/events, scripted metadata, structured data, unimplemented errors, dense maps, memory buffers, process/thread-plan/stop-info types, queue types, register contexts, and unwind support.

## Integration Points

`Process` owns `ThreadList` and concrete threads. `ThreadPlan` is a friend and uses protected plan-stack operations. `Target` contributes synthetic frame-provider descriptors, settings, and expression options. `SystemRuntime` contributes queue data, extended backtraces, and function-call safety. Stack-frame, operating-system, history-thread, and SB API layers all consume `Thread`.

## Risks

Thread state is split across user resume state, temporary resume state, private stop info, public stop info, and plan stacks; mixing these can resume a suspended user thread or report the wrong stop. Derived destructors must call `DestroyThread` while virtual methods are still usable. Stack-frame provider recursion and `ClearStackFrames` require synchronization. Checkpoint restoration must restore stop info and registers or expression calls can corrupt debuggee state.

## Test/Build Signals

Build signals include concrete process thread subclasses satisfying pure virtual methods. Runtime signals include correct selected-thread/frame events, stepping behavior, breakpoint step-over setup, expression call checkpoint/restore, queue metadata retrieval, synthetic frame-provider chains, stack clearing under provider activity, and accurate stop reasons after plan completion or discard.
