# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedProcessInterface.h

## Purpose
Declares the scripting bridge for scripted process plugins.

## Important APIs and Data Structures
`ScriptedProcessInterface` exposes capabilities, attach/launch/resume/stop, memory region lookup, memory read/write style hooks, thread info, register context access, loaded images, and stop data.

## Control Flow
The process plugin delegates process operations to the script object and converts dictionaries/blobs into LLDB process, thread, and memory models.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Scripted process data must be internally consistent. Incorrect memory regions, thread ids, or resume status can make the target appear alive while operations fail.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
