# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedBreakpointInterface.h

## Purpose
Declares the scripting bridge for scripted breakpoint resolvers and callbacks.

## Important APIs and Data Structures
`ScriptedBreakpointInterface` exposes resolver callbacks, search depth, short help, hit testing through `WasHit`, and `SetBreakpoint`.

## Control Flow
Breakpoint code calls into the script object during resolution and hit evaluation; default methods are permissive so scripts can override only needed behavior.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Returning permissive defaults can mask incomplete scripts. Callback failures must not crash stop handling or leave breakpoints in inconsistent state.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
