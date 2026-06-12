# Research: sources/llvm-project/lldb/examples/python/scripted_step.py

## Purpose
`scripted_step.py` is an LLDB scripted thread-plan example. It documents LLDB's plan stack model and provides several scripted stepping classes that can be invoked with `thread step-scripted -C`.

## Important APIs and Data Structures
The script defines four plan classes. `SimpleStep` single-steps from the current PC until execution leaves a 20-byte range. `StepWithPlan` queues LLDB's built-in step-over-range plan for a 20-byte range and completes when that child plan completes. `StepCheckingCondition` repeatedly steps over source-line ranges in the starting frame and stops when local variable `a` equals 20 or the frame changes. `FinishPrintAndContinue` queues a step-out plan, prints register `rax` when the plan completes or becomes stale, and continues execution.

Each class uses the scripted plan callbacks expected by LLDB: `explains_stop(event)`, `should_stop(event)`, `should_step()`, optional `is_stale()`, and `stop_description(stream)`.

## Control Flow
LLDB constructs the class with a `thread_plan` and dictionary. The plan either requests instruction stepping through `should_step()` or delegates to a queued child plan. On process stops, LLDB asks whether the plan explains the stop and whether it should stop. Classes call `SetPlanComplete(True)` when their job is done. `StepCheckingCondition` queues the next source-line range until the condition is satisfied. `FinishPrintAndContinue` deliberately returns false from `should_stop()` after printing so the process continues.

## Dependencies
The only runtime dependency is `lldb`. The plans use `SBThreadPlan`, `SBThread`, `SBFrame`, `SBAddress`, `SBLineEntry`, `SBValue`, `SBError`, register lookup, and LLDB stop-reason constants.

## Integration Points
The file is loaded into LLDB with `command script import scripted_step.py`, then classes are referenced by fully qualified Python class name in `thread step-scripted -C scripted_step.<ClassName>`.

## Risks
The examples assume specific context: `StepCheckingCondition` requires a local integer variable named `a`; `FinishPrintAndContinue` assumes an `rax` register and is therefore x86_64-specific. `SimpleStep` does not handle stepping into another frame while still in the address range, which the comments identify as a limitation. Calling command-line commands from thread plans is avoided because it is unsafe.

## Test/Build Signals
No standalone tests exist. LLDB smoke tests should import the script, invoke each class on a stopped process, and check plan completion messages, frame-change behavior, `a == 20` stopping, and `rax` printing on step-out.
