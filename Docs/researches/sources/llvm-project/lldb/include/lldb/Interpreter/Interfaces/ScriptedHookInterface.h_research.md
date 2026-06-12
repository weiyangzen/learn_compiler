# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedHookInterface.h

## Purpose
Declares the scripting bridge for debugger hooks.

## Important APIs and Data Structures
`ScriptedHookInterface` defines `SupportedHookMethods` flags, `GetSupportedMethods`, and handlers such as module loaded/unloaded callbacks.

## Control Flow
The hook manager queries supported methods, then invokes only the handlers advertised by the script object when matching debugger events occur.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Hooks run during debugger event processing, so slow or throwing scripts can disrupt module-load workflows. Supported-method flags must match implemented callbacks.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
