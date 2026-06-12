# Research: sources/llvm-project/lldb/examples/python/performance.py

## Purpose
`performance.py` is an LLDB Python API example for launching a target, measuring breakpoint setup and total run time, reacting to process events, stepping a few times, and sampling host memory usage. It is both an API demonstration and a small benchmark harness.

## Important APIs and Data Structures
`Timer` is a context manager that records elapsed time. `Action` is an abstract stop-handler base; `PlanCompleteAction` reacts to `eStopReasonPlanComplete`, and `BreakpointAction` reacts to selected breakpoints. `TestCase` owns `SBDebugger`, `SBTarget`, `SBProcess`, `SBLaunchInfo`, an event listener, and lists of user/builtin actions. `WaitForNextProcessEvent()` is the central state-machine method.

`Measurement` is an abstract measurement base. `MemoryMeasurement` shells out to `top` and parses configured memory statistics into `self.value`. `TesterTestCase` creates a target, sets a breakpoint at `main`, launches, steps over breakpoint and plan-complete stops, then kills after a fixed number of steps.

## Control Flow
The module imports or locates `lldb`, initializes the debugger when run as a script, constructs `TesterTestCase`, and runs it on `sys.argv[1:]`. `TesterTestCase.Run()` creates the target, times breakpoint creation, registers stop actions, launches, and loops on `WaitForNextProcessEvent()` until `self.done`. The event loop ignores restarted/running states, marks terminal states done, selects the first thread with an actionable stop reason, invokes user actions for each thread, and exits on fatal exceptions.

## Dependencies
It depends on `lldb`, `optparse`, `os`, `platform`, `re`, `resource`, `sys`, `subprocess`, and `time`. `MemoryMeasurement` assumes a `top -l 1 -pid ... -stats ...` implementation, which is Darwin-specific.

## Integration Points
The file exercises core SB APIs: `SBDebugger.Create`, `CreateTarget`, `BreakpointCreateByName`, `SBLaunchInfo`, `SBProcess` events, thread stop reasons, selected-thread mutation, `StepOver`, and `Kill`.

## Risks
`time.clock()` was removed in modern Python, so the timer is not portable. `BreakpointAction.__init__()` references `self.target` when creating breakpoints by name or location, but `Action` does not define it; the shipped path avoids this by passing an existing breakpoint. `MemoryMeasurement` parsing is host-output fragile and Darwin-only. Fatal stop handling calls `sys.exit(1)` from inside the event loop.

## Test/Build Signals
There are no unit tests. A smoke run needs an executable argument with a `main` symbol and an LLDB Python environment. Expected signals are printed breakpoint creation time, stop-reason logs in verbose mode, five step-over actions, total time, and memory statistics.
