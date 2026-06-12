# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandReturnObject.h

## Purpose
Declares the result container used by LLDB commands to return output, diagnostics, structured errors, and status.

## Important APIs and Data Structures
`CommandReturnObject` stores command text, output/error streams, immediate streams, status, diagnostic data, color setting, and helpers for appending messages, setting errors, retrieving strings/data, and checking success.

## Control Flow
A command receives a result object, writes normal output and errors, sets status, and the interpreter later prints or returns the collected data through CLI or API callbacks.

## Dependencies
Depends on streams, structured data, status/error handling, diagnostics rendering, and LLDB command status enums.

## Integration Points
This is the bridge between command implementations, command interpreter printing, SB APIs, transcripts, and test assertions.

## Risks
Commands must set status consistently with output. Structured diagnostics can be lost if converted to plain strings too early, and immediate streams need careful flushing behavior.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
