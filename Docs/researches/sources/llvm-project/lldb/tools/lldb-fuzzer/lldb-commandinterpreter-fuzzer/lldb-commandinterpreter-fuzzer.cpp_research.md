# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-commandinterpreter-fuzzer/lldb-commandinterpreter-fuzzer.cpp

## Purpose
Implements a libFuzzer harness that feeds arbitrary strings into `SBCommandInterpreter::HandleCommand`.

## Important APIs/Data Structures
Uses `LLVMFuzzerInitialize`, `LLVMFuzzerTestOneInput`, `SBDebuggerContextManager`, `SBDebugger`, `SBTarget`, `SBCommandInterpreter`, and `SBCommandReturnObject`.

## Control Flow
Initialization calls `SBDebugger::Initialize`. For each input, the harness creates a thread-local context manager, converts bytes into a string, creates a debugger and dummy target, gets the command interpreter, handles the command if valid, deletes the target, destroys the debugger, and garbage-collects modules.

## Dependencies
Depends on LLDB public SB API and local `utils/SBDebuggerContextManager.h` for termination lifetime management.

## Integration Points
Exercises LLDB command parsing and dispatch through public API rather than internal parser functions. It integrates with CMake's command-interpreter fuzzer target and dictionary.

## Risks
Fuzzer inputs may trigger commands with side effects in the dummy debugger context; the harness limits this by using a dummy target and destroying state each iteration. Global LLDB state and module garbage collection remain shared risk areas.

## Test/Build Signals
Build signal is the `lldb-commandinterpreter-fuzzer` target. Runtime signals are crashes, sanitizer findings, and artifacts under the configured command interpreter artifact prefix.
