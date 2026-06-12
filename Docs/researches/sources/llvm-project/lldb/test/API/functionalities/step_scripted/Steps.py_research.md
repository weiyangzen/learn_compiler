# Research: sources/llvm-project/lldb/test/API/functionalities/step_scripted/Steps.py

## Purpose
Python support module for the `step_scripted` LLDB API test. It provides local behavior consumed by the test harness or LLDB scripting interface.

## Important APIs/Data Structures
- Classes: `StepWithChild`, `StepOut`, `StepScripted`, `StepSingleInstruction`, `StepSingleInstructionWithStepOver`, `StepUntil`, `StepReportsStopOthers`
- Script/callback methods: `should_stop`, `should_step`
- LLDB Python API symbols used: `lldb.SBError`

## Control Flow
- Control flow is direct: imported helpers are invoked by adjacent test code or by LLDB script loading.

## Dependencies
- Imports: `import lldb`

## Integration Points
- Loaded through `command script import`, scripted process launch metadata, or LLDB plugin registration in the related tests.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Validated indirectly when the owning LLDB API test imports or uses this module successfully.
