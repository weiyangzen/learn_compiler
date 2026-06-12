# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/dbgeng.py

## Purpose
This file implements Dexter's `DebuggerBase` adapter for Windows dbgeng. It provides a minimal single-step debugger backend using the local ctypes dbgeng wrappers.

## Important APIs/Data Structures
`DbgEng` stores `breakpoints`, `running`, `finished`, `step_info`, and a dbgeng `client`. It implements debugger identity, version, lifecycle, launch, stepping, step-info conversion, availability checks, and expression evaluation.

## Control Flow
`_load_interface()` rejects unsupported architectures and non-Windows platforms. `_custom_init()` calls `setup.setup_everything` and marks the run active. `launch()` asserts no command-line arguments and probes current state. `step_in()` delegates to `setup.step_once`, marks finished on `None`, and stores frames. `_get_step_info()` converts probed frames into `FrameIR`, `StackFrame`, `ProgramState`, and watched `ValueIR` objects.

## Dependencies
It depends on `platform`, `typing.List`, `DebuggerBase`, `watch_is_active`, `dex.dextIR`, Dexter exceptions, `ReturnCode`, and Windows-only local `setup`, `probe_process`, and `breakpoint` modules.

## Integration Points
`Debuggers.py` registers this backend as `dbgeng`. `DefaultController` can drive it by single stepping; `ConditionalController` explicitly rejects it for conditional commands. Expression evaluation flows through `client.Control.Evaluate`.

## Risks
Conditional breakpoints, deletion, trigger IDs, script mode, and command-line arguments are not implemented. `go()` single-steps as a workaround. The backend is Windows-only and sensitive to Python bitness.

## Test/Build Signals
Signals are controlled unsupported-platform errors off Windows, successful setup to `main` on Windows, populated `StepIR` objects during stepping, and `ValueIR` results for primitive expressions.
