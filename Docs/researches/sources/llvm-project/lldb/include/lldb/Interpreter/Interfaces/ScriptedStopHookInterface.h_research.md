# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedStopHookInterface.h

## Purpose
Declares the scripting bridge for stop hooks executed when a process stops.

## Important APIs and Data Structures
`ScriptedStopHookInterface` derives from `ScriptedInterface`, requires `CreatePluginObject(scripted_metadata, target_sp)`, and exposes `HandleStop(exe_ctx, output_sp)` returning `llvm::Expected<bool>` where true means the target should stop.

## Control Flow
When a stop hook matches, LLDB creates or reuses the scripted plugin object, calls `HandleStop` with the current execution context and output stream, and treats missing returns or errors conservatively as stop decisions.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Stop hooks run on a sensitive path after process stop. Slow scripts or unhandled errors can make stepping and breakpoint stops unreliable, so the default stop-on-error behavior must be preserved.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
