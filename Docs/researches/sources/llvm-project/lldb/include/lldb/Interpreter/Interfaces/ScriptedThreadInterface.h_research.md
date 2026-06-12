# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedThreadInterface.h

## Purpose
Declares the scripting bridge for scripted thread objects.

## Important APIs and Data Structures
`ScriptedThreadInterface` exposes thread id, name, state, queue, stop reason, stack frames, register info/context, extended info, and scripted frame plugin name.

## Control Flow
A scripted process or OS plugin reports thread dictionaries; LLDB queries this interface to populate thread lists, stops, registers, and stack presentation.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Invalid thread ids or states can break selection and stop handling. Register and frame data must stay coherent across calls.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
