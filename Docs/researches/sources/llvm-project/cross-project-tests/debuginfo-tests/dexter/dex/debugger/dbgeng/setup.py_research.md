# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/setup.py

## Purpose
This file sets up a dbgeng debugging session for Dexter, runs the debuggee to `main`, configures symbols and exception behavior, and provides single-step and cleanup helpers.

## Important APIs/Data Structures
ctypes structures `STARTUPINFOA` and `PROCESS_INFORMATION` mirror Windows process structures but are not used by the active flow. Functions include `fetch_local_function_syms`, `break_on_all_but_main`, `setup_everything`, `step_once`, `main_loop`, and `cleanup`.

## Control Flow
`setup_everything` creates a `Client`, enables initial break, creates and attaches to the process, enables line loading, waits for initial attach, enables line stepping and C++ expressions, sets a breakpoint on `main`, runs to it, sets breakpoints on local functions except `main`, configures exception second commands to quit/detach, and returns the client. `step_once` executes `p`, waits for an event, detects debuggee exit, and probes state.

## Dependencies
It depends on `ctypes`, local `client`, `control`, `symbols`, `probe_state`, and `utils`.

## Integration Points
`DbgEng._custom_init` calls `setup_everything`; `DbgEng.step_in` calls `step_once`; `_custom_exit` calls `cleanup`. The setup relies on `Symbols` to find the executable module and `main`.

## Risks
The code assumes an ASCII command line and a symbol named `main`. It calls `client.TerminateProcesses()` in error paths even though `client` is a module import, not the `Client` instance. Breakpoints set in `break_on_all_but_main` are not retained for later cleanup.

## Test/Build Signals
Signals are reaching `main` within timeout, successful symbol line loading, successful primitive stepping, and cleanup terminating the debuggee.
