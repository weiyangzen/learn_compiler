# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-target-fuzzer/lldb-target-fuzzer.cpp

## Purpose
Fuzzes LLDB target creation by writing input bytes to a temporary file and calling `SBDebugger::CreateTarget` on it.

## Important APIs/Data Structures
Uses `LLVMFuzzerInitialize`, `LLVMFuzzerTestOneInput`, `SBDebuggerContextManager`, `TempFile`, `SBDebugger`, `SBTarget`, and `SBModule::GarbageCollectAllocatedModules`.

## Control Flow
Initialization calls `SBDebugger::Initialize`. Each input creates a temp file, creates a debugger, attempts to create a target from the temp path, deletes the target, destroys the debugger, and garbage-collects modules.

## Dependencies
Depends on LLDB SB API and local fuzzer utilities for temporary-file and debugger lifetime handling.

## Integration Points
This harness reaches object-file probing, target setup, and related plugin code through the public SB API.

## Risks
If temp-file creation fails the harness returns 1, which can be interpreted as a fuzzer failure depending on runner behavior. Repeated debugger creation/destruction stresses global LLDB state.

## Test/Build Signals
Build signal is the target fuzzer executable. Runtime signals are libFuzzer artifacts with `target-` prefix and sanitizer crashes in target/object-file loading.
